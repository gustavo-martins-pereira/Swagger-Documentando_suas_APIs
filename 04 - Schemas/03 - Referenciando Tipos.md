# Referenciando Tipos

## 🔗 A propriedade `$ref`

Para usar um componente em outro ponto do documento, basta referenciá-lo com a propriedade `$ref`. O valor é uma string com o caminho até a definição:

```yaml
$ref: "#/components/schemas/Especialidade"
```

| Parte | Significado |
|---|---|
| `#` | Raiz do documento atual |
| `/components` | Seção de componentes |
| `/schemas` | Categoria do componente |
| `/Especialidade` | Nome do tipo, exatamente como foi definido |

> ⚠️ As aspas são necessárias: sem elas, o YAML interpreta o `#` como início de um comentário e a referência fica vazia.

## 📋 Referência dentro de um array

Na listagem, a resposta é um array de especialidades. O `$ref` entra em `items`, no lugar da descrição completa do objeto:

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
                type: array
                items:
                  $ref: "#/components/schemas/Especialidade"
```

## 📄 Referência direta no `schema`

Quando a resposta é um único objeto, como no cadastro e na busca por ID, o `$ref` fica diretamente dentro de `schema`:

```yaml
paths:
  /especialidades/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        '200':
          description: Especialidade encontrada
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Especialidade"
```

A referência também funciona no `requestBody`, desde que a estrutura seja a mesma. No cadastro, o corpo da requisição tem apenas a `descricao`, sem o `id`, e por isso não corresponde ao tipo `Especialidade`.

## ♻️ Referenciando outros componentes

O `$ref` não se limita aos schemas. Se a mesma resposta aparece em vários endpoints, com a mesma descrição e o mesmo conteúdo, ela pode ser definida em `components/responses` e referenciada por inteiro. O caminho segue a mesma lógica, mudando apenas a categoria: `#/components/responses/NomeDaResposta`.

Com isso, cada estrutura é definida em um único lugar, e uma alteração no componente vale para todos os pontos que o referenciam.
