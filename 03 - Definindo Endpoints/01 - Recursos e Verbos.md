# Recursos e Verbos

## 🛣️ Definindo os endpoints com `paths`

A propriedade `paths` fica na raiz do documento e reúne os endpoints da API. Ela é um objeto organizado em níveis:

1. A **URL** do recurso, sempre começando com `/`;
2. O **verbo HTTP** (`get`, `post`, `put`, `delete` etc.);
3. As **informações da operação**, como o `summary`, um resumo curto do que ela faz.

```yaml
paths:
  /especialidades:
    get:
      summary: Recupera todas as especialidades
```

Uma mesma URL pode ter vários verbos, e cada combinação de URL e verbo é uma operação diferente. Na documentação, cada operação aparece como um item que pode ser expandido para mostrar seus parâmetros e suas respostas.

## 🌐 Definindo os servidores com `servers`

O Swagger consegue disparar requisições de teste pela própria documentação, no botão **Execute**. Para isso, precisa saber em qual servidor a API está.

Sem essa informação, ele usa o endereço onde a documentação está aberta. No Swagger Editor, por exemplo, a requisição iria para `editor.swagger.io/especialidades`, que não é a API.

O endereço é informado em `servers`, também na raiz do documento:

```yaml
servers:
  - url: https://<id-do-projeto>.mockapi.io
    description: API de teste
```

A URL final da requisição é a junção da `url` do servidor com o caminho definido em `paths`:

```
https://<id-do-projeto>.mockapi.io + /especialidades
```

> ⚠️ A `url` do servidor não deve terminar com `/`. Como os caminhos já começam com uma barra, o endereço final ficaria com duas.

### Mais de um servidor

A propriedade `servers` é um **array**, e no YAML cada item de um array começa com `-`. Com mais de um servidor, a documentação exibe uma lista para escolher qual deles vai receber as requisições:

```yaml
servers:
  - url: https://<id-do-projeto>.mockapi.io
    description: API de teste
  - url: https://api.exemplo.com
    description: API de produção
```

> 💡 Vale ter cuidado ao incluir o servidor de produção: as requisições disparadas pela documentação são reais e podem alterar dados.

## 🔎 Conferindo a requisição

Para verificar se a requisição foi mesmo enviada, basta abrir as ferramentas de desenvolvedor do navegador (`F12`) na aba **Network** e clicar em **Execute**. Ali aparecem a URL chamada e a resposta do servidor, o que ajuda a identificar, por exemplo, um endereço errado em `servers`.

## 📥 Respostas são obrigatórias

Mesmo com a requisição funcionando, a resposta pode não ser exibida na documentação enquanto o documento tiver erros. Nesse caso, falta a propriedade `responses`, obrigatória em toda operação, que descreve as respostas possíveis do endpoint, como:

- `200` em caso de sucesso;
- `500` em caso de erro no servidor.
