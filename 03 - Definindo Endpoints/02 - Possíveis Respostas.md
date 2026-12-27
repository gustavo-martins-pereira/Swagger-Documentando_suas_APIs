# Possíveis Respostas

## 📥 A propriedade `responses`

Toda operação precisa informar suas respostas possíveis em `responses`. Ela é um objeto em que cada chave é um **código de status HTTP**:

```yaml
paths:
  /especialidades:
    get:
      summary: Recupera todas as especialidades
      responses:
        '200':
          description: Sucesso
```

Um endpoint pode ter quantas respostas forem necessárias, como `200` para sucesso e `500` para erro no servidor.

> ⚠️ A `description` é obrigatória em cada resposta. Já o conteúdo (`content`) é opcional.

## 📄 Conteúdo da resposta

O `content` descreve o corpo da resposta. Cada chave dentro dele é um **media type** (ou MIME type), que indica o formato do conteúdo:

- `application/json`
- `application/xml`
- `text/html`
- `text/plain`

A mesma resposta pode ter mais de um media type, caso a API devolva o conteúdo em formatos diferentes.

## 🧬 Descrevendo a estrutura com `schema`

Dentro do media type, o conteúdo pode ser descrito com exemplos prontos ou com um `schema`, que define a **estrutura** dos dados. A partir do schema, o próprio Swagger monta um exemplo de resposta.

A propriedade `type` indica o tipo do dado, e as mais comuns são:

| Tipo | Representa | Complemento |
|---|---|---|
| `string` | Texto | |
| `integer` | Número inteiro | |
| `object` | Objeto | `properties`, com os campos do objeto |
| `array` | Lista | `items`, com o tipo de cada item |

Uma especialidade é um objeto com `id` e `descricao`:

```yaml
schema:
  type: object
  properties:
    id:
      type: integer
    descricao:
      type: string
```

Como o endpoint devolve **todas** as especialidades, o retorno é um array, e o objeto passa a ser a definição de cada item:

```yaml
paths:
  /especialidades:
    get:
      summary: Recupera todas as especialidades
      responses:
        '200':
          description: Sucesso
          content:
            application/json:
              schema:
                type: array
                items:
                  type: object
                  properties:
                    id:
                      type: integer
                    descricao:
                      type: string
```

## ▶️ Testando pela documentação

Com a resposta mapeada, clicar em **Execute** faz uma requisição real para a API e exibe:

- O comando **curl** equivalente, para repetir a requisição no terminal;
- A **URL** chamada;
- O **código de status** e o **corpo** da resposta;
- Os **cabeçalhos** da resposta.

Assim, além de documentar a API, o Swagger também serve como um ambiente de testes para ela.
