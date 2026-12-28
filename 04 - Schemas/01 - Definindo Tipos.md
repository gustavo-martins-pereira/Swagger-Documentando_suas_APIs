# Definindo Tipos

## 🧭 O problema da repetição

Conforme a documentação cresce, as mesmas estruturas se repetem. O objeto de uma especialidade, com `id` e `descricao`, por exemplo, aparece na listagem, na busca por ID e no cadastro. Além de deixar o documento longo, isso dificulta a manutenção: qualquer mudança precisa ser feita em todos os lugares.

A solução é definir a estrutura uma única vez, em um local separado, e reutilizá-la.

## 🧩 A propriedade `components`

O `components` fica na raiz do documento e reúne definições reutilizáveis, separadas por categoria:

| Propriedade | O que guarda |
|---|---|
| `schemas` | Tipos e estruturas de dados |
| `responses` | Respostas |
| `parameters` | Parâmetros |
| `examples` | Exemplos |
| `requestBodies` | Corpos de requisição |
| `headers` | Cabeçalhos |

## 🏷️ Criando um tipo em `schemas`

Dentro de `schemas`, cada chave é o **nome do tipo**, e o valor é a sua definição. Um tipo simples para representar um ID fica assim:

```yaml
components:
  schemas:
    Id:
      title: Id
      description: Identificador único de um recurso
      type: integer
      minimum: 1
```

- `title` e `description`: documentam o tipo;
- `type`: define o tipo do dado;
- `minimum`: define uma restrição, no caso, que o ID não pode ser menor que 1.

Os tipos criados são listados na seção **Schemas** da documentação, abaixo dos endpoints.

> 💡 Enquanto um tipo não é usado em nenhum lugar do documento, o Swagger Editor exibe um aviso. Ele não impede a documentação de funcionar.

## 📏 Restrições de valores

Além do tipo, o schema pode limitar os valores aceitos. As restrições disponíveis dependem do tipo:

| Tipo | Restrições |
|---|---|
| `integer` e `number` | `minimum` e `maximum` |
| `string` | `minLength` e `maxLength` |

A mesma ideia vale para tipos mais complexos: um objeto inteiro, como uma especialidade, também pode virar um tipo em `schemas` e ser reaproveitado em todo o documento.
