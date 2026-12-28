# Swagger - Documentando suas APIs

- Entenda o que é Swagger
- Documente detalhes de sua API
- Informe os endpoints e operações disponíveis
- Organize o código de sua documentação
- Disponibilize as ferramentas em sua infraestrutura

## 🔗 Links Úteis

- [Swagger: Documentando suas APIs](https://cursos.alura.com.br/course/swagger-documentando-apis) - URL do curso.
- [Swagger Editor](https://editor.swagger.io/) - Editor online para escrever e visualizar documentações OpenAPI.
- [Especificação OpenAPI](https://spec.openapis.org/oas/latest.html) - Documentação oficial da especificação.

## 01 - Conhecendo a Ferramenta
- Entender o Swagger como um conjunto de ferramentas para design, documentação e geração de código de APIs;
- Conhecer as três ferramentas open source do Swagger: Swagger Editor, Swagger UI e Swagger Codegen;
- Utilizar o Swagger Editor para escrever a documentação e o Swagger UI para disponibilizá-la de forma visual;
- Compreender que a documentação segue um formato específico, interpretado pelas ferramentas do Swagger.

## 02 - Definindo a API
- Simular uma API com o MockAPI, sem depender de linguagem ou instalação;
- Iniciar um documento OpenAPI em YAML, informando a versão da especificação com a chave `openapi`;
- Descrever a API no objeto `info`, com título, descrição e versão;
- Informar os termos de serviço, o contato e a licença com `termsOfService`, `contact` e `license`;
- Adicionar um link para uma documentação externa com `externalDocs`, na raiz do documento.

## 03 - Definindo Endpoints
- Definir os endpoints da API em `paths`, organizados por URL e verbo HTTP;
- Informar os servidores da API em `servers` para disparar requisições pela própria documentação;
- Descrever as respostas possíveis em `responses`, com código de status, formato e estrutura dos dados;
- Utilizar `schema` para definir a estrutura do conteúdo e `example` para mostrar um exemplo pronto;
- Definir parâmetros da requisição com `parameters`, em um verbo específico ou em todos os verbos de uma URL;
- Descrever os dados enviados no corpo da requisição com `requestBody`.

## 04 - Schemas
- Centralizar definições reutilizáveis em `components`, evitando repetição na documentação;
- Criar tipos em `schemas`, com título, descrição e restrições de valores;
- Definir objetos com `type: object`, descrevendo cada campo em `properties`;
- Referenciar componentes em outros pontos do documento com `$ref`;
- Definir arrays com `type: array`, informando em `items` o que existe dentro da lista;
- Conhecer os tipos de dados disponíveis e seus formatos, como `date-time` e `double`.

## 05 - Segurança
- Compreender o fluxo de autenticação por token, do login ao envio nas próximas requisições;
- Definir a forma de autenticação da API em `securitySchemes`, dentro de `components`;
- Configurar a autenticação por token com `type: http` e `scheme: bearer`;
- Exigir autorização com `security`, em uma operação específica ou em toda a API;
- Utilizar o botão **Authorize** do Swagger UI para enviar o token nas requisições.

## 06 - Infra Própria
