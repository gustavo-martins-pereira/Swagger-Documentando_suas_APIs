# Parâmetros na Requisição

## 🔗 Parâmetros na URL

Para buscar uma única especialidade, o ID é enviado na própria URL, como em `/especialidades/1`. Na documentação, a parte variável da URL fica entre chaves:

```yaml
paths:
  /especialidades/{id}:
```

O nome do parâmetro é livre, mas todo parâmetro declarado na URL precisa ser definido em `parameters`. Sem isso, o editor acusa erro.

## 🧩 Definindo com `parameters`

A propriedade `parameters` é um **array**, em que cada item descreve um parâmetro:

```yaml
paths:
  /especialidades/{id}:
    get:
      summary: Recupera uma especialidade pelo ID
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
```

| Propriedade | Função |
|---|---|
| `name` | Nome do parâmetro, idêntico ao que está entre chaves na URL |
| `in` | Local em que o parâmetro é enviado |
| `required` | Indica se o parâmetro é obrigatório |
| `schema` | Tipo do valor esperado |

Os valores mais comuns para o `in` são:

- `path`: faz parte do caminho da URL, como em `/especialidades/1`;
- `query`: enviado na query string, como em `/especialidades?id=1`. Nesse caso, o parâmetro não aparece entre chaves na URL.

> ⚠️ Parâmetros do tipo `path` são sempre obrigatórios, então precisam ter `required: true`.

Com o parâmetro definido, a documentação exibe um campo para preencher o valor antes de disparar a requisição.

## 📥 Mais de uma resposta

A busca por ID tem dois resultados possíveis: a especialidade é encontrada (`200`) ou não existe (`404`).

```yaml
responses:
  '200':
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
  '404':
    description: Especialidade não encontrada
    content:
      application/json:
        example: Not found
```

Como a resposta é uma única especialidade, o schema é um `object`, e não um `array`.

### `schema` ou `example`

- **`schema`**: descreve a estrutura da resposta, e o Swagger monta um exemplo a partir dela;
- **`example`**: mostra diretamente um exemplo do conteúdo. É útil em respostas simples, como uma mensagem de erro fixa.

## ♻️ Compartilhando parâmetros entre verbos

O `parameters` pode ficar em dois níveis:

- **Dentro de um verbo**: vale apenas para aquela operação;
- **Direto na URL**, no mesmo nível dos verbos: vale para todas as operações daquela URL.

```yaml
paths:
  /especialidades/{id}:
    parameters:
      - name: id
        in: path
        required: true
        schema:
          type: integer
    get:
      summary: Recupera uma especialidade pelo ID
      # respostas omitidas
```

Assim, se a mesma URL também tiver `put` e `delete`, o `id` não precisa ser definido de novo em cada um deles.
