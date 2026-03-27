# Projeto de Entrevista Tecnica - Frontend 

Este repositorio define um desafio de frontend para vaga Fullstack.

## Objetivo

Implementar um autocomplete de cidades da Bahia, consumindo uma API backend.

## Liberdade de Implementacao

Voce pode usar qualquer framework, biblioteca de UI, gerenciador de estado ou cliente HTTP.

Frameworks preferenciais (nao obrigatorios):

- React
- Svelte

Exemplos de opcoes aceitas:

- Svelte (SvelteKit)
- React (Next.js, Vite)

## Requisitos Obrigatorios

1. Input de busca com autocomplete.
2. Dropdown de sugestoes atualizado conforme digitacao.
3. Debounce de 500ms antes de chamar a API.
4. Parametro `limit` para controlar quantidade maxima de sugestoes.
5. Tratamento de loading, erro e estado vazio.
6. Ignorar maiusculas/minusculas e acentos na experiencia de busca.
7. Codigo em TypeScript.
8. README com instrucoes de execucao.

## Integracao com Backend

Endpoint:

`GET /v1/cities/:search?limit=10`

Exemplo:

`GET http://localhost:3000/v1/cities/sal?limit=5`

Resposta esperada:

```json
[
  "Salvador",
  "Santo Antonio de Jesus",
  "Simoes Filho"
]
```

## Entrega Esperada

1. Projeto executável localmente.
2. Explicacao curta das decisões técnicas.
4. Pontos não concluidos (se houver) e proximos passos.

## Avaliacao

Criterios detalhados em `docs/EVALUATION.md`.
Contrato da API em `docs/API-CONTRACT.md`.

## Observacao Importante

Nao e obrigatorio finalizar 100% do desafio.
Queremos observar raciocinio, qualidade de codigo, clareza de comunicacao e capacidade de priorizacao.
