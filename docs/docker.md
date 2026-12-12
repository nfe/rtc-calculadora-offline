# Guia Docker (calculadora offline)

Guia de como fazer. Para a matriz de versões, veja `matriz-versoes.md`.

## Pré-requisitos

- Docker 24+ e `gh` autenticado.
- 4 GB livres de disco. Rode `df -h /` antes.
- Portas livres: 8080, 8081, 8082 e 80.

## Subir

```bash
gh release download --repo nfe/rtc-calculadora-offline --pattern calculadora.tar.gz --clobber
gh release download --repo nfe/rtc-calculadora-offline --pattern SHA256SUMS.txt --clobber
sha256sum --ignore-missing -c SHA256SUMS.txt
docker import calculadora.tar.gz calculadora-image
docker run -t -i --rm -p 8080:8080 -p 8081:8081 -p 8082:8082 -p 80:80 -w /calculadora calculadora-image bash start.sh
```

Teste: `curl -s http://localhost:8080/calculadora/dados-abertos/versao`.

## Parar e limpar

`Ctrl+C` encerra o container (`--rm` apaga). Para apagar a imagem: `docker rmi calculadora-image`.

## Troubleshooting

| Sintoma | Causa provável | Ação |
|---|---|---|
| Erro de banco / `calculadora-pro.db` não existe | A base não foi gerada (compilou do código-fonte sem rodar o Flyway) | Use a imagem da release, ou rode `./migrate.sh` em `codigo-fonte-backend/` |
| `unable to open database file` | O perfil abre o SQLite em modo leitura (`mode=ro`) e o caminho `./calculadora/db/` está errado | Rode com `-w /calculadora` como no comando acima |
| `UnsupportedClassVersionError` ou erro de Java 25 | O JDK da máquina é mais novo ou mais antigo que o do `pom.xml` (`java.version` 21) | Use a imagem Docker, ou instale JDK 21 para compilar |
| `port is already allocated` | Porta ocupada | Troque o lado esquerdo: `-p 18080:8080` |
| `docker import` falha por disco | Imagem grande | Libere disco; não use `docker system prune` em máquina compartilhada |
| Checksum não confere | Download incompleto | Baixe de novo com `--clobber` |

## Licença do pacote offline

O pacote oficial da Receita Federal não traz licença neste espelho. O código próprio do repositório segue a [LICENSE](../LICENSE) (MIT) e o [NOTICE](../NOTICE), que separam o que é da NFE.io do que é redistribuição do pacote público oficial. Antes de redistribuir fora da NFE.io, valide com o jurídico. Use a calculadora como motor de cálculo; não a apresente como produto da NFE.io.
