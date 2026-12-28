# Parâmetro Security

## 🔒 Exigindo autorização em uma operação

Depois de definir um esquema em `securitySchemes`, a propriedade `security` informa **onde** ele é exigido. Em uma operação específica, ela fica no mesmo nível de `responses`:

```yaml
paths:
  /especialidades:
    get:
      responses:
        '200':
          description: Lista de especialidades
      security:
        - auth: []
```

O `security` é uma lista com as formas de autenticação aceitas. Em cada item:

- a **chave** é o nome do esquema, exatamente como foi definido em `securitySchemes`;
- o **valor** é um array de escopos, usado com OAuth 2.0 e OpenID Connect. Para os demais tipos, como `http` e `apiKey`, ele fica vazio.

> 💡 Quando há mais de um item na lista, basta atender a um deles para a requisição ser autorizada.

## 🌐 Exigindo autorização em toda a API

Para não repetir a configuração em cada operação, o `security` pode ser definido na **raiz do documento**, no mesmo nível de `paths` e `components`:

```yaml
security:
  - auth: []

paths:
  # ...
```

Assim, todas as operações passam a exigir a autorização. Se uma delas precisar ser pública, como o login, uma lista vazia remove a exigência:

```yaml
paths:
  /login:
    post:
      security: []
      responses:
        '200':
          description: Token de acesso
```

O `security` de uma operação sempre substitui o que foi definido na raiz.

## 📨 O que muda no Swagger UI

As operações protegidas exibem um **cadeado**, que indica se há um token informado no botão **Authorize**:

| Situação | O que acontece na requisição |
|---|---|
| Com token informado | O cabeçalho `Authorization: Bearer <token>` é enviado |
| Sem token, ou após o logout | O cabeçalho não é enviado |

O envio pode ser conferido na aba **Network** das ferramentas de desenvolvedor do navegador, nos cabeçalhos da requisição.

> ⚠️ O `security` apenas documenta a exigência e faz o Swagger UI enviar o token. Quem de fato bloqueia o acesso é a API, que deve responder com um erro, como `401`, quando a autorização estiver ausente ou for inválida.
