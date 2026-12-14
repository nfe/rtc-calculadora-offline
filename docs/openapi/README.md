# OpenAPI por release

Objetivo: guardar um `openapi.json` por release, para comparar mudanças de contrato entre versões (modelo: [`stripe/openapi`](https://github.com/stripe/openapi)).

## Como gerar

1. Suba a calculadora (ver `../docker.md`).
2. Baixe o contrato: `curl -s http://localhost:8080/api-docs -o docs/openapi/openapi-pacote-AAAAMMDD-HHMMSS.json` (caminho padrão do springdoc; definido em `application-offline.yml`, chave `springdoc.api-docs.path`).
3. Faça commit no mesmo PR que atualiza `matriz-versoes.md`.

## Estado

Nenhum `openapi.json` está versionado ainda. Não foi possível gerar um aqui: o download do pacote oficial falha deste ambiente (ver NFE-498). Gere o primeiro arquivo quando o sync voltar a funcionar.
