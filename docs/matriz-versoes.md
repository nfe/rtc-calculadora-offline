# Matriz de versões e como atualizar a base

Este fork espelha o pacote offline oficial da Receita Federal. Esta página liga cada release do fork à versão do pacote, à versão do código e à versão da base de dados.

## Como ler a matriz

| Coluna | Significado | Onde ver |
|---|---|---|
| Release do fork | Tag `pacote-AAAAMMDD-HHMMSS` | `gh release list --repo nfe/rtc-calculadora-offline` |
| Pacote oficial | Mesma data/hora da tag; vem da 1ª linha de `versoes.txt` | Asset `versoes.txt` da release |
| Código (`pom.xml`) | `<version>` do backend | `codigo-fonte-backend/pom.xml` |
| Base de dados (V00xx) | Última linha da tabela `VERSAO_BASE_DADO` | `GET /calculadora/dados-abertos/versao` ou `codigo-fonte-backend/flyway/sql` |

| Release do fork | Código | Base (V00xx) | Em produção NFE.io |
|---|---|---|---|
| `latest` (18/03/2026, release antiga) | 1.1.0 | ver `flyway/sql/V1_0_1__versao_base_dado.sql` (última: 0.0.7) | Preencher na próxima atualização |

> A matriz começa nesta linha. Preencha uma linha nova a cada release, com o valor de `versoes.txt`. Não invente valores: copie do asset.
> O workflow `daily.yml` cria as tags `pacote-*` desde a correção do keepalive (PR #3). Releases anteriores usam a tag `latest`.

## Como atualizar a base de dados

1. Veja a versão atual: `gh release list --repo nfe/rtc-calculadora-offline -L 3`.
2. Se existir release `pacote-*` mais nova, baixe a imagem (ver `docs/docker.md`).
3. A imagem já traz o banco SQLite gerado. Não rode `migrate.sh` à mão, exceto se você compila o código-fonte.
4. Para gerar a base do código-fonte: `cd codigo-fonte-backend && ./migrate.sh`. O script apaga `calculadora/db/*` e roda `flyway:migrate`.
5. Confira a versão: `GET /calculadora/dados-abertos/versao` (ou a última linha de `VERSAO_BASE_DADO`).
6. Registre a linha nova na matriz acima, no mesmo PR.

## Regra de ouro

`codigo-fonte-backend/` é sobrescrito a cada sync. Não edite arquivos ali. Documentação do fork fica em `docs/`, `README.md` e `SECURITY.md`.

## Referências

- [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/): formato do `CHANGELOG.md`.
- [Diátaxis](https://diataxis.fr/): como separamos tutorial, guia, referência e explicação.
