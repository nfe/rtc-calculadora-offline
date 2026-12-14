# Exemplos de uso da API

Todos os dados são **SINTÉTICOS**. Os corpos de entrada vêm dos fixtures de teste do backend (`codigo-fonte-backend/src/test/resources/entradas/`). Nenhuma resposta aqui foi capturada de uma execução: rode o comando e confira a saída da sua versão.

Base: `http://localhost:8080` (ver `docker.md`). Cálculo: `POST /calculadora/regime-geral`.

```bash
curl -s -X POST http://localhost:8080/calculadora/regime-geral \
  -H 'Content-Type: application/json' -d @entrada.json
```

## 1. Imposto Seletivo (IS)

Item com `impostoSeletivo` e `tributacaoRegular`. Fixture `calculoscorretos/Teste_000001_4.json`.

```json
{
  "id": "6194602ea71cbf9431c236de4409d920",
  "versao": "0.0.1",
  "dataHoraEmissao": "2027-01-01T09:50:05-03:00",
  "municipio": 4314902,
  "uf": "RS",
  "itens": [{
    "numero": 1, "ncm": "24021000", "cst": "550", "cClassTrib": "550001",
    "baseCalculo": 200, "quantidade": 1, "unidade": "VN",
    "impostoSeletivo": { "cst": "000", "cClassTrib": "000001", "baseCalculo": 200,
                         "quantidade": 1, "unidade": "VN", "impostoInformado": 0 },
    "tributacaoRegular": { "cst": "000", "cClassTrib": "000001" }
  }]
}
```

Atenção: o IS depende da data do fato gerador. Veja os bugs conhecidos do IS em 2026 no upstream (issue #20).

## 2. Monofasia

CST `620`, cClassTrib `620001`, NCM de combustível. Fixture `calculoscorretos/Teste_620001_1.json`. A resposta traz os grupos de monofasia (`GrupoMonofasiaOutput`).

```json
{
  "id": "6194602ea71cbf9431c236de4409d920",
  "versao": "0.0.1",
  "dataHoraEmissao": "2027-01-01T09:50:05-03:00",
  "municipio": 4314902,
  "uf": "RS",
  "itens": [{
    "numero": 1, "ncm": "27101259", "cst": "620", "cClassTrib": "620001",
    "baseCalculo": 200, "quantidade": 10, "unidade": "VN"
  }]
}
```

## 3. Compra governamental

O retorno inclui o grupo `gTribCompraGov` quando a classificação tributária do item o exige. **Pendente:** o repositório não tem fixture de entrada para este caso. Antes de documentar o corpo, confirme a classificação na tabela de classificações (`GET /calculadora/dados-abertos/classificacoes-tributarias/cbs-ibs`).

## 4. Erro no formato RFC 9457 (Problem Details)

CST `550` sem o grupo `tributacaoRegular` gera erro de validação. Fixture `validacoes/Teste_validacao_13_TributacaoRegularNaoInformadaException.json`.

Campos da resposta de erro: `type`, `title`, `status`, `detail`, `timestamp`. O `type` é `<base>/errors/<slug>`. Slugs em `ProblemType.java`, por exemplo `grupo-tributacao-regular-nao-informado`, `campo-invalido`, `erro-nomenclatura`.

```json
{
  "type": "http://localhost:8080/errors/grupo-tributacao-regular-nao-informado",
  "title": "Grupo de tributação regular não informado",
  "status": 400,
  "detail": "(mensagem da exceção)",
  "timestamp": "(instante UTC)"
}
```

Os valores de `status` e `detail` acima são ilustrativos. Confira na sua versão.

## Referências

- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457): Problem Details for HTTP APIs.
