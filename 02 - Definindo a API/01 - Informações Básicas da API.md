# Informações Básicas da API

## 🧪 API de exemplo

Para documentar uma API não é preciso desenvolvê-la do zero. Com o [MockAPI](https://mockapi.io) é possível criar uma **mock API**, ou seja, uma API simulada, sem depender de nenhuma linguagem ou instalação.

O exemplo é uma API de consultório com dois recursos, cada um com seu CRUD completo (listar, buscar, cadastrar, editar e remover):

- **Especialidades**;
- **Médicos**, com nome, CRM e o ID da especialidade.

## 📄 Versão da especificação

A primeira informação do documento é o formato utilizado, que define como o Swagger Editor interpreta o restante. As opções são `swagger: "2.0"` ou `openapi: 3.0.0`:

```yaml
openapi: 3.0.0
```

Sem essa chave, o editor não consegue renderizar a documentação.

> 💡 No Swagger Editor, o atalho `Ctrl + Espaço` mostra as opções disponíveis para o ponto do documento em que o cursor está.

## 🔤 YAML ou JSON

O documento pode ser escrito em **YAML** ou **JSON**, e o editor permite converter de um para o outro. O YAML costuma ser mais simples de ler e escrever.

No YAML, a hierarquia é definida pela **indentação**: tudo o que estiver dois espaços à frente de uma chave pertence a ela.

## 🏷️ O objeto `info`

A propriedade `info` é obrigatória e reúne os dados que descrevem a API. Ela é um objeto, então precisa ter outras propriedades dentro dela:

```yaml
openapi: 3.0.0
info:
  title: API de consultório
  description: API para controlar médicos e suas especialidades dentro do consultório
  version: 0.0.1
```

| Propriedade | Obrigatória | Função |
|---|---|---|
| `title` | Sim | Nome da API |
| `version` | Sim | Versão da API |
| `description` | Não | Explica o propósito da API |

A visualização ao lado do editor é atualizada conforme o documento é digitado, e os erros de estrutura são exibidos junto com ela.

> ⚠️ `version` é a versão da **API** documentada, e não da especificação. A versão da especificação fica na chave `openapi`.

## 🛣️ O que falta no documento

Com o `info` preenchido, a API já é renderizada, mas o documento ainda não está completo: falta a propriedade `paths`, também obrigatória, onde ficam os endpoints.

O `info` também aceita dados opcionais, como contato e licença, e o documento pode ter links para uma documentação externa.
