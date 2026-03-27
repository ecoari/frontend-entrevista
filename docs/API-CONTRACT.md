# Contrato de API - Autocomplete de Cidades

## Endpoint

`GET /v1/cities/:search?limit=10`

## Parametros

- `search` (path, obrigatorio): termo digitado.
- `limit` (query, opcional): maximo de resultados.
  - padrao: 10
  - maximo recomendado: 50

## Exemplo de Requisicao

`GET http://localhost:3000/v1/cities/vitoria?limit=5`

## Exemplo de Resposta (200)

```json
[
  "Vitória da Conquista"
]
```

## Possiveis Erros

- `400`: entrada inválida (ex.: limit não numérico).

## Regras de Busca

- filtro parcial
- case-insensitive
- accent-insensitive
- ordenacão alfabética
- respeito ao `limit`
