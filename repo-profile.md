# Repo profile: api-deuda-patente-argentina

## GitHub creation settings

- Owner: patente-ar
- Repository name: api-deuda-patente-argentina
- Visibility: Public
- Add README: yes
- .gitignore: Node
- License: MIT License
- Homepage: https://patente.ar/api-deuda-patente
- Description: API de deuda de patente por dominio para flotas, seguros, gestorias y operaciones vehiculares en Argentina.

## Topics

api, argentina, patente, deuda, arba, agip, webhooks, openapi

## SEO positioning

- Primary keyword: API deuda patente
- Secondary keywords: API de deuda de patente en Argentina, patente_deuda, API vehicular Argentina, API patente argentina
- Canonical commercial page: https://patente.ar/api-deuda-patente
- Public informational page: https://patente.ar/deuda-patente
- Brand/entity link: https://patente.ar

## Repository features

- Enable Issues for integration questions.
- Enable Discussions only if there is time to moderate.
- Enable GitHub Pages from the `docs/` folder on `main`.
- Pin this repo on the GitHub profile after the README is published.
- Keep default branch as `main`.

## GitHub API metadata command

```bash
GH_TOKEN="$(security find-generic-password -a patente-ar -s codex-github:doc-apis-github -w)"
gh repo edit patente-ar/api-deuda-patente-argentina \
  --description "API de deuda de patente por dominio para flotas, seguros, gestorias y operaciones vehiculares en Argentina." \
  --homepage "https://patente.ar/api-deuda-patente" \
  --enable-issues=true
gh repo edit patente-ar/api-deuda-patente-argentina --add-topic "api,argentina,patente,deuda,arba,agip,webhooks,openapi"
```
