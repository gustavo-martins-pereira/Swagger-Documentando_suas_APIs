# Definindo Arrays

## 🗂️ Tipos de dados

Todo schema é construído a partir de um destes tipos:

| Tipo | O que representa | Formatos comuns |
|---|---|---|
| `integer` | Número inteiro | `int32`, `int64` |
| `number` | Número que pode ter casas decimais | `float`, `double` |
| `string` | Texto, incluindo datas | `date`, `date-time` |
| `boolean` | Verdadeiro ou falso | - |
| `object` | Conjunto de propriedades, no formato chave e valor | - |
| `array` | Lista de itens de um dos tipos | - |

Nos números, o `double` tem mais precisão que o `float`:

```yaml
preco:
  type: number
  format: double
```

## 📋 A propriedade `items`

Enquanto um objeto tem `properties`, um array tem `items`, que define **o que existe dentro da lista**. Essa propriedade é obrigatória sempre que o `type` for `array`.

O `items` é um schema como qualquer outro, então aceita título, descrição, restrições e qualquer tipo de dado. A estrutura pode ser descrita ali mesmo:

```yaml
components:
  schemas:
    Especialidades:
      type: array
      items:
        type: object
        properties:
          id:
            type: integer
          descricao:
            type: string
```

Ou, se o item já existe como componente, basta referenciá-lo:

```yaml
components:
  schemas:
    Especialidade:
      type: object
      properties:
        id:
          type: integer
        descricao:
          type: string
    Especialidades:
      type: array
      items:
        $ref: "#/components/schemas/Especialidade"
```

## 🔗 Usando o array como componente

Com o tipo `Especialidades` definido, a resposta da listagem não precisa mais declarar o array. Ela referencia o componente diretamente:

```yaml
paths:
  /especialidades:
    get:
      responses:
        '200':
          description: Lista de especialidades
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Especialidades"
```

O resultado na documentação é o mesmo de declarar o array com `items` dentro da resposta. A diferença está na organização:

- **`Especialidade`**: representa um único objeto, usado na busca por ID e na resposta do cadastro;
- **`Especialidades`**: representa a lista desses objetos, usada na listagem.

> 💡 Criar um componente para o array compensa quando a mesma lista aparece em mais de um endpoint. Se ela é usada uma única vez, declarar o array na própria resposta é suficiente.
