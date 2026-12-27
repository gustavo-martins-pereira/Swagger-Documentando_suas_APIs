# Links, Contato e Licença

Além do título, da descrição e da versão, a documentação pode trazer informações de apoio para quem consome a API: **termos de serviço**, **contato**, **licença** e **documentação externa**. Todas são opcionais e aparecem como links no cabeçalho da documentação.

## 📜 Termos de serviço

A propriedade `termsOfService` fica dentro do objeto `info` e recebe a URL da página com os termos de uso da API:

```yaml
info:
  termsOfService: https://mockapi.io
```

O valor precisa ser uma URL. O texto do link é definido pela própria ferramenta e não pode ser personalizado.

## 📧 Contato

O objeto `contact`, também dentro do `info`, indica a quem recorrer em caso de dúvidas ou problemas com a API:

```yaml
info:
  contact:
    name: Suporte a Devs
    email: contato@example.com
    url: https://mockapi.io
```

| Propriedade | Obrigatória | Função |
|---|---|---|
| `name` | Não | Nome da pessoa ou equipe responsável |
| `email` | Não | Gera um link para enviar um e-mail |
| `url` | Não | Gera um link para o site do contato |

É possível informar só o e-mail, só o site ou ambos.

## ⚖️ Licença

O objeto `license`, dentro do `info`, informa como a API pode ser utilizada:

```yaml
info:
  license:
    name: "Licença: GPLv3"
    url: https://www.gnu.org/licenses/gpl-3.0.html
```

| Propriedade | Obrigatória | Função |
|---|---|---|
| `name` | Sim | Texto exibido, normalmente o nome da licença |
| `url` | Não | Página com o texto completo da licença |

> ⚠️ As aspas em `"Licença: GPLv3"` são necessárias porque, no YAML, dois-pontos seguidos de espaço separam uma chave do seu valor. Sem elas, o documento fica inválido.

## 📚 Documentação externa

Nem tudo cabe na documentação interativa. Pode existir uma documentação mais formal e extensa, que explica, por exemplo, o propósito de cada recurso ou como conseguir uma chave de acesso. A propriedade `externalDocs` cria um link para ela:

```yaml
externalDocs:
  description: Documentação burocrática
  url: https://mockapi.io
```

| Propriedade | Obrigatória | Função |
|---|---|---|
| `url` | Sim | Endereço para onde o link aponta |
| `description` | Não | Texto exibido no link |

> 💡 Como o texto e a URL são livres, o `externalDocs` pode apontar para qualquer página útil a quem consome a API, como "Saiba mais sobre nossos planos".

## 🌳 Documento completo

`termsOfService`, `contact` e `license` pertencem ao `info`, enquanto o `externalDocs` fica na **raiz** do documento, no mesmo nível de `openapi` e `info`:

```yaml
openapi: 3.0.0
info:
  title: API de consultório
  description: API para controlar médicos e suas especialidades dentro do consultório
  version: 0.0.1
  termsOfService: https://mockapi.io
  contact:
    name: Suporte a Devs
    email: contato@example.com
    url: https://mockapi.io
  license:
    name: "Licença: GPLv3"
    url: https://www.gnu.org/licenses/gpl-3.0.html
externalDocs:
  description: Documentação burocrática
  url: https://mockapi.io
```

O editor ainda acusa um erro nesse documento, pois falta a propriedade obrigatória `paths`, que define os endpoints da API.
