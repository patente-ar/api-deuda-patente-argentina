# Changelog

## 3.0.0 - 2026-09-18

- One provider request and one real requestId per logical consultation.
- Exact HTTP 202 acknowledgement: status, requestId, executionUnits.
- Mandatory Idempotency-Key, retained after uncertain acceptance (503).
- Up to 1500 identifiers for supported batch products.
- GET and webhook share the final envelope and preserve all original artifacts.
- Existing requests retain their original contract.

## 1.0.0 - 2026-06-30

- Initial public API examples for patente_deuda.
