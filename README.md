# Judit API — Documentação

Repositório oficial da documentação da **Judit API** (`https://docs.judit.io`), construído com [Mintlify](https://mintlify.com).

## Rodar localmente

```bash
npx mint dev
```

Para validar links internos antes de abrir PR:

```bash
npx mint broken-links
```

## Estrutura do repositório

- `docs.json` — configuração do Mintlify, navegação (`pt-BR` e `en`) e lista de specs OpenAPI.
- `openapi/` — especificações OpenAPI dos serviços (`requests.json`, `tracking.json`, `lawsuits.json`, `vault.json`, `miner.yaml`).
- Páginas em **português (`pt-BR`)** — ficam na raiz do repositório (ex.: `introduction/`, `requests/`, `cache-judit/`, `tracking/`, `file-transfer/`, `api-reference/endpoint/`).
- Páginas em **inglês (`en`)** — espelho da estrutura em `en/` (ex.: `en/tracking/`, `en/api-reference/endpoint/`).
- `snippets/` — componentes e trechos MDX reutilizáveis.
