# Security Schemes

## 🔐 Autenticação na documentação

A maioria das APIs exige algum processo de autenticação. A documentação precisa informar duas coisas:

1. **Como** a autenticação é feita: por token, chave de API ou outro mecanismo;
2. **Onde** ela é exigida: quais endpoints só podem ser acessados com autorização.

A primeira parte é descrita em `securitySchemes`, dentro de `components`.

## 🎫 Como funciona a autenticação por token

1. O cliente envia usuário e senha para um endpoint de login;
2. O servidor valida os dados e devolve um token, como um JWT;
3. Nas próximas requisições, o cliente envia apenas o token, sem repetir usuário e senha;
4. O servidor verifica se o token é válido e, a partir disso, autoriza ou não a requisição.

Esse tipo de token é chamado de **bearer** (portador): quem o envia se apresenta como o portador dele. O envio é feito no cabeçalho `Authorization`:

```
Authorization: Bearer <token>
```

## 🧩 Definindo um esquema de segurança

Cada chave dentro de `securitySchemes` é o nome de um esquema, escolhido livremente. Para autenticação por token:

```yaml
components:
  securitySchemes:
    auth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

- `type`: tipo do mecanismo de segurança;
- `scheme`: esquema de autenticação HTTP utilizado. Apesar do nome parecido, não tem relação com o `schema` que descreve dados;
- `bearerFormat`: opcional e apenas informativo, indica o formato do token.

O `type` aceita os seguintes valores:

| Tipo | Quando usar |
|---|---|
| `http` | Autenticação pelo cabeçalho `Authorization`, como `bearer` e `basic` |
| `apiKey` | Chave de API fornecida ao cliente, enviada em um cabeçalho, na URL ou em um cookie |
| `oauth2` | Autorização pelos fluxos do OAuth 2.0 |
| `openIdConnect` | Autenticação com OpenID Connect |

## 🔓 O botão Authorize

Com o esquema definido, o Swagger UI passa a exibir o botão **Authorize**. Nele, é informado o token devolvido pelo login da API, que fica armazenado para ser enviado nas requisições feitas pela documentação.

> 💡 No campo do botão, informe somente o token. O prefixo `Bearer` é adicionado automaticamente.

> ⚠️ Definir o esquema não protege nenhum endpoint na documentação. O token só é enviado nas operações que declaram precisar dessa autorização.
