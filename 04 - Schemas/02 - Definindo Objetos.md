# Definindo Objetos

## 🧱 Um tipo com propriedades

Além de tipos simples, como um número ou um texto, o `schemas` permite definir **objetos**. Nesse caso, o `type` é `object`, e os campos ficam dentro de `properties`, cada um com o seu próprio tipo:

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
```

O tipo `Especialidade` representa um objeto com um `id` inteiro e uma `descricao` em texto. O `title` e a `description` continuam disponíveis, mas são opcionais.

Restrições como `minimum` e `maxLength` não se aplicam ao objeto em si, e sim às propriedades dele.

## 📅 Formato de uma string

Uma `string` pode ter um `format`, que detalha o que o texto representa. É o caso das datas, que não têm um tipo próprio:

```yaml
dataCadastro:
  type: string
  format: date-time
```

| Formato | Exemplo |
|---|---|
| `date` | `2024-05-20` |
| `date-time` | `2024-05-20T10:30:00Z` |

Para um texto comum, como a `descricao`, o `format` não é necessário.

## ♻️ O que vale a pena virar componente

Um componente é qualquer definição que possa ser **reutilizada em vários lugares**. Ele fica fora dos `paths`, sem depender de nenhuma operação específica.

A escolha da categoria depende do que se repete:

- **`schemas`**: quando a estrutura de dados se repete. Se o mesmo recurso aparece em formatos diferentes, como uma especialidade com e sem o `id`, cada formato pode ser um schema;
- **`responses`**: quando a resposta inteira se repete. Se o cadastro e a busca por ID devolvem a especialidade completa, a resposta pode ser definida uma única vez. Ela recebe um nome e é escrita da mesma forma que dentro de uma operação, com `description` e `content`.

> 💡 Nomes iguais em categorias diferentes não entram em conflito: pode existir um schema `Especialidade` e uma resposta `Especialidade`.

Definir o componente não altera os endpoints. Para ter efeito, ele precisa ser referenciado nos lugares em que a estrutura é usada.
