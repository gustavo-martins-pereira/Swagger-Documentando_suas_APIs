# Dados no Corpo

## ➕ Vários verbos na mesma URL

O cadastro de uma especialidade usa a mesma URL da listagem, `/especialidades`, mudando apenas o verbo. Não é preciso criar uma URL como `/especialidades/nova`: basta adicionar o `post` no mesmo nível do `get`:

```yaml
paths:
  /especialidades:
    get:
      summary: Recupera todas as especialidades
      # respostas omitidas
    post:
      summary: Cria uma nova especialidade
```

### `summary` e `description`

- **`summary`**: resumo curto, visível na lista de endpoints;
- **`description`**: explicação mais detalhada, exibida ao expandir o endpoint. É opcional e útil quando o resumo não basta.

## 📤 Definindo o corpo com `requestBody`

Os dados enviados no corpo da requisição são descritos em `requestBody`. A estrutura é a mesma das respostas: `content`, o media type e o `schema`:

```yaml
requestBody:
  required: true
  content:
    application/json:
      schema:
        type: object
        properties:
          descricao:
            type: string
```

O schema tem apenas a `descricao`, pois o `id` é gerado pela API.

> ⚠️ Por padrão, o corpo é considerado opcional. O `required: true` indica que ele precisa ser enviado.

Ao testar pela documentação, o campo do corpo já vem preenchido com um JSON de exemplo, montado a partir do schema.

## 📥 Resposta do cadastro

Um cadastro bem-sucedido devolve o status `201` (*Created*), com a especialidade criada no corpo, já com o `id`. A operação completa fica assim:

```yaml
post:
  summary: Cria uma nova especialidade
  requestBody:
    required: true
    content:
      application/json:
        schema:
          type: object
          properties:
            descricao:
              type: string
  responses:
    '201':
      description: Sucesso
      content:
        application/json:
          schema:
            type: object
            properties:
              id:
                type: integer
              descricao:
                type: string
```

> 💡 Quando o formato da resposta não é conhecido, dá para documentar só o status e a descrição, disparar a requisição e completar o schema com base no que a API devolveu.

## 🧭 Formas de enviar dados

| Forma | Onde é definida | Uso comum |
|---|---|---|
| Path | `parameters`, com `in: path` | Identificar um recurso |
| Query | `parameters`, com `in: query` | Filtros e paginação |
| Header | `parameters`, com `in: header` | Metadados da requisição |
| Cookie | `parameters`, com `in: cookie` | Dados de sessão |
| Corpo | `requestBody` | Dados para criar ou atualizar um recurso |

## 🔄 CRUD completo

As operações de um CRUD se dividem em duas URLs:

| URL | Verbo | Operação |
|---|---|---|
| `/especialidades` | `get` | Listar todas |
| `/especialidades` | `post` | Criar |
| `/especialidades/{id}` | `get` | Buscar uma |
| `/especialidades/{id}` | `put` | Atualizar |
| `/especialidades/{id}` | `delete` | Remover |
