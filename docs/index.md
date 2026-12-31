# API de deuda de patente en Argentina

[![Docs](https://img.shields.io/badge/docs-patente.ar-0A66C2)](https://patente.ar/api-deuda-patente)
[![Playground](https://img.shields.io/badge/playground-probar%20API-7C3AED)](https://patente.ar/desarrolladores/api?tab=playground)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-16A34A)](../openapi/openapi.yaml)
[![Webhooks](https://img.shields.io/badge/webhooks-HMAC%20SHA--256-7C3AED)](#webhooks)
[![Examples](https://img.shields.io/badge/examples-curl%20%7C%20Node.js%20%7C%20Python-F97316)](#inicio-rapido)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](../LICENSE)

Integra deuda fiscal vehicular en flujos de venta, seguros, financiacion, gestorios y control de flotas con un contrato API simple.

Esta documentacion publica esta pensada para que un equipo tecnico entienda el contrato de integracion, pruebe el flujo en Playground y sepa cuando pedir la habilitacion comercial de API deuda patente.

## Inicio rapido

- Endpoint: `https://api.patente.ar/v1/consultas`
- Estado: `https://api.patente.ar/v1/consultas/{requestId}`
- Producto: `patente_deuda`
- Entrada: `plate`
- Ejemplo: `AB123CD`
- OpenAPI: [openapi.yaml](../openapi/openapi.yaml)
- Ejemplos: [curl](../examples/curl/consulta.sh), [Node.js](../examples/node/consulta.mjs), [Python](../examples/python/consulta.py)

## Casos de uso

- Transferencias.
- Financiacion.
- Seguros.
- Flotas.
- Backoffice.

## Activar API y probar en Playground

Para probar API deuda patente sin armar un backend desde cero, crea una cuenta en patente.ar, pedi habilitar la API `patente_deuda` y usa el Playground para ejecutar requests con API keys, payloads de ejemplo, idempotencia, webhooks y logs.

| Paso | Link | Que hacer |
| --- | --- | --- |
| 1 | [Crear cuenta en patente.ar](https://patente.ar/registro) | Registrar la cuenta de empresa o equipo que va a consumir la API. |
| 2 | [Pedir habilitacion de la API](https://patente.ar/contacto?asunto=Habilitar%20API%20patente_deuda) | Solicitar que activen el producto `patente_deuda` y el esquema de creditos. |
| 3 | [Abrir el Playground](https://patente.ar/desarrolladores/api?tab=playground) | Probar payloads reales de integracion, revisar respuestas y validar webhooks sin publicar credenciales. |
| 4 | [Pasar a produccion](https://patente.ar/api-deuda-patente) | Configurar API keys, webhook firmado, idempotencia y trazabilidad por `requestId`. |

El Playground requiere iniciar sesion y tener el modulo API habilitado para la cuenta. Si todavia no aparece, pedi la habilitacion desde el link anterior.


## Request

```http
POST /v1/consultas HTTP/1.1
Host: api.patente.ar
Authorization: Bearer pa_live_xxx
Content-Type: application/json
Idempotency-Key: orden-externa-001
x-token: orden-externa-001
```

```json
{
  "patente": [
    "AB123CD"
  ],
  "jurisdiccion": [
    "pba",
    "caba"
  ]
}
```

La API key se envia en `Authorization: Bearer <api-key>`. `Idempotency-Key` es obligatoria (hasta 160 caracteres, sin saltos de linea): conserva la misma clave, payload y x-token al reintentar. Una clave nueva representa otra consulta y puede volver a consumir creditos.

Admite hasta 1500 identificadores unicos normalizados por consulta. Se envia un unico lote al proveedor, sin dividirlo por patente o VIN; todo el lote comparte un solo requestId. Un lote mayor se rechaza completo antes del despacho.

## Response aceptada

HTTP `202 Accepted` confirma que el proveedor acepto la consulta y devuelve exactamente estos tres campos:

```json
{
  "status": "accepted",
  "requestId": "req_01HZX...",
  "executionUnits": 2
}
```

`requestId` es el ID real devuelto por el proveedor y se trata como un valor opaco. `executionUnits` cuenta las unidades de ejecucion; no es el importe de creditos. No se devuelven `accepted` ni `responses`. Ante HTTP `503 PROVIDER_ACCEPTANCE_UNKNOWN`, espera los 5 segundos de `Retry-After` y conserva la misma Idempotency-Key y el mismo payload: el reintento concilia la operacion sin volver a enviarla al proveedor. `PROVIDER_ACCEPTANCE_EXPIRED` indica que vencio la conciliacion sin ID confirmado; esa clave tampoco relanza la consulta. Revisa el caso antes de iniciar otra operacion. El cierre sin respuesta llega a las 24 horas mas 5 minutos de gracia; AUBASA conserva 90 minutos y una reserva de 105 minutos. Un callback posterior al cierre no reabre la consulta ni vuelve a liquidar creditos. `PROVIDER_IDENTITY_CONFLICT` devuelve HTTP 503 no reintentable cuando las confirmaciones traen IDs contradictorios; requiere revision y no autoriza otro envio. Los requests historicos conservan su contrato original.

## Consultar estado

Guarda el requestId y consulta GET /v1/consultas/{requestId} con la misma Bearer key. El envelope final coincide con el webhook; mientras procesa, status es processing y results es null.

```bash
curl --fail-with-body \
  -H 'Authorization: Bearer pa_live_xxx' \
  https://api.patente.ar/v1/consultas/req_01HZX...
```

## Webhooks

Los resultados asincronicos pueden recibirse por webhook firmado con HMAC SHA-256. Si la entrega falla, usa el endpoint de estado como fallback.

El resultado final de GET y del webhook es el mismo envelope con `api`, `requestId`, `timestamp`, `status` y `results`. `api` contiene el slug canonico `patente_deuda`. Un resultado parcial puede incluir `providerStatus`; un fallo puede incluir `error`. Mientras procesa, GET devuelve `status: processing` y `results: null`.

```json
{
  "api": "patente_deuda",
  "requestId": "req_01HZX...",
  "timestamp": "2026-09-18T12:05:00.000Z",
  "status": "completed",
  "results": {
    "csv": "https://drive.patente.ar/patente_deuda/req_01HZX/result.csv",
    "xlsx": null,
    "error": null,
    "zips": [],
    "credits_used": 1,
    "credits_left": 148
  }
}
```

El lote conserva los archivos consolidados originales del proveedor. No se separan ni recombinan por identificador y no se genera un archivo que no exista en origen. Los reintentos del webhook conservan el body final persistido; los registros historicos conservan su version.

| Campo | Tipo | Semantica |
| --- | --- | --- |
| `csv` | `string \| null` | URL raw del CSV consolidado, o null si no se genero. |
| `xlsx` | `string \| null` | URL raw del XLSX consolidado, o null si no se genero. |
| `error` | `string \| null` | URL raw del CSV de errores, o null si no se genero. |
| `zips` | `string[]` | Todas las URLs raw de ZIP, en su orden original; [] cuando no hay archivos. No existe zip singular. |
| `credits_used` | `number` | Creditos de gestion consumidos en Patente.ar. |
| `credits_left` | `number \| null` | Saldo local luego de liquidar; null si no hay snapshot. |

Las URLs son valores opacos: no las reconstruyas ni modifiques. Un resultado parcial conserva los archivos disponibles.

### Para que sirve la firma HMAC v2

La API key `pa_live_...` autentica las consultas que tu sistema envia a patente.ar. El secreto `whsec_...` tiene otra funcion: permite que tu backend compruebe que un webhook fue firmado por patente.ar y que el body no fue modificado. HMAC no cifra el payload.

El secreto `whsec_...` vive unicamente en el backend receptor o en su secret manager. **No va en Postman, en frontend, en repositorios ni en logs.** Una coleccion de Postman solo necesita la API key Bearer para enviar consultas; Postman no recibe el webhook.

Patente.ar firma exactamente:

```text
signed_payload = x-patente-timestamp + "." + raw_body
signature      = HMAC-SHA256(webhook_secret, signed_payload)
header         = "v2=" + lowercase_hex(signature)
```

El header `x-patente-timestamp` contiene epoch segundos del intento de entrega. No lo confundas con el campo ISO `timestamp` del JSON, que representa la finalizacion del resultado y puede ser mucho mas antiguo.

Headers enviados:

| Header | Uso |
| --- | --- |
| `x-patente-timestamp` | Epoch segundos incluido en el HMAC. |
| `x-patente-signature-v2` | Firma actual con formato exacto `v2=<64 hex minusculas>`. |
| `x-patente-signature-v2-previous` | Firma con el secreto anterior durante una rotacion, si aplica. |
| `x-patente-request-id` | Copia de `body.requestId`; hay que exigir que ambos coincidan. |
| `x-patente-api-key` | Prefijo publico de la key, nunca la credencial Bearer completa. |
| `x-token` | Correlacion opcional copiada de la consulta original. |

Solo el timestamp del header y el body crudo estan cubiertos por el HMAC. `x-patente-request-id`, `x-patente-api-key` y `x-token` son metadata: no los uses como autoridad sin validar primero la firma. El request ID confiable es el que queda dentro del body firmado.

### Orden de verificacion

1. Captura los bytes exactos del body antes de cualquier parser JSON. En Express usa `express.raw({ type: "application/json" })` antes de `express.json()`; en FastAPI usa `await request.body()`; en PHP usa `file_get_contents("php://input")`.
2. Exige un timestamp decimal y rechaza entregas fuera de una tolerancia de +/- 300 segundos.
3. Exige el formato exacto `^v2=([0-9a-f]{64})$`. No aceptes `v1=`, firmas sin prefijo, mayusculas ni caracteres extra.
4. Calcula HMAC-SHA256 sobre `timestamp + "." + raw_body` sin parsear, reserializar, normalizar espacios ni cambiar encoding.
5. Compara el digest en tiempo constante.
6. Recién entonces parsea JSON y exige que `body.requestId` coincida con `x-patente-request-id`.

Una diferencia de espacios, saltos de linea u orden de claves cambia la firma. Conserva siempre el body crudo que recibio el servidor.

### Replay y deduplicacion

La ventana temporal evita replays antiguos, pero una entrega valida todavia puede repetirse dentro de esos 300 segundos o por un retry posterior con otra firma. La firma y el timestamp cambian entre intentos; no sirven como clave de deduplicacion.

Despues de validar HMAC, crea una identidad estable con la key local que hizo match, el `body.requestId` firmado y el hash del body, por ejemplo:

```text
dedupe_key = SHA-256(local_key_id + "\0" + body.requestId + "\0" + SHA-256(raw_body))
```

Registra esa identidad y encola el trabajo de forma atomica. Responde 2xx solo despues de una aceptacion durable; si ya fue procesada, la misma entrega debe volver a responder 200/204 sin repetir efectos. Si no pudiste persistirla, responde 5xx para permitir el retry.

### Rotacion del secreto

Durante la ventana de rotacion valida uno de estos pares exactos:

- `x-patente-signature-v2` con el secreto nuevo/actual.
- `x-patente-signature-v2-previous` con el secreto anterior.

No mezcles headers y secretos indistintamente. Guarda ambos secretos en el backend durante la transicion y elimina el anterior al vencer la ventana. El secreto no debe registrarse ni incluirse en respuestas, errores o telemetria.

### Ejemplos ejecutables

- [Node.js](../webhooks/node/verify-signature.mjs)
- [Python](../webhooks/python/verify_signature.py)
- [PHP](../webhooks/php/verify_signature.php)
- [Vector HMAC compartido](../webhooks/test-vector.json)

Los tests de los tres lenguajes cubren el vector valido y rechazan body o timestamp modificados, secreto incorrecto, firma vencida, prefijo `v1=`, firma desnuda, mayusculas y sufijos o longitudes invalidas.

## Confianza operativa

- Consulta por patente y jurisdicciones configurables.
- Idempotencia para reintentos seguros.
- Resultado por webhook cuando el proveedor responde de forma asincronica.



## Links

- Producto comercial: [https://patente.ar/api-deuda-patente](https://patente.ar/api-deuda-patente)
- Crear cuenta: [https://patente.ar/registro](https://patente.ar/registro)
- Habilitar API: [https://patente.ar/contacto?asunto=Habilitar%20API%20patente_deuda](https://patente.ar/contacto?asunto=Habilitar%20API%20patente_deuda)
- Playground: [https://patente.ar/desarrolladores/api?tab=playground](https://patente.ar/desarrolladores/api?tab=playground)
- Sitio principal: [https://patente.ar](https://patente.ar)
- Paginas por jurisdiccion: [jurisdicciones](./jurisdicciones/)
- Repositorio: [https://github.com/patente-ar/api-deuda-patente-argentina](https://github.com/patente-ar/api-deuda-patente-argentina)
