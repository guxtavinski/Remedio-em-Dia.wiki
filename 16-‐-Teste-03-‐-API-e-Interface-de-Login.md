# Teste 03 - API e Interface de Login

## Testes de API

### API CT05 - Login com email vazio

#### Endpoint

```http
POST /login
```

#### Requisição

```json
{
  "email": "",
  "senha": "senha123"
}
```

#### Resultado esperado

```text
E-mail inválido
```

#### Validações automatizadas

- HTTP 400
- `status`: `erro`
- `mensagem`: `E-mail inválido`
- `codigoErro`: `EMAIL_INVALIDO`

---

### API CT06 - Login com senha vazia

#### Endpoint

```http
POST /login
```

#### Requisição

```json
{
  "email": "joao@email.com",
  "senha": ""
}
```

#### Resultado esperado

```text
Credenciais inválidas
```

#### Validações automatizadas

- HTTP 401
- `status`: `erro`
- `mensagem`: `Credenciais inválidas`
- `codigoErro`: `CREDENCIAIS_INVALIDAS`

---

## Testes de Interface Web

| Caso de Teste | Entrada | Resultado Esperado |
|---------------|---------|--------------------|
| WEB CT05 | E-mail vazio e senha preenchida | Email invalido |
| WEB CT06 | E-mail cadastrado e senha vazia | Credenciais invalidas |

Observação: a API segue as mensagens acentuadas documentadas na wiki. A interface web atual (`login.html`) exibe as mensagens sem acento, por isso os asserts de interface usam exatamente o texto renderizado na tela.

## Implementacao

Arquivos adicionados ao repositorio:

- `api_tests.robot`
- `web_tests.robot`

As suítes permitem sobrescrever o ambiente sem editar os arquivos:

- `BASE_API` para a URL base da API, com padrão `http://localhost:8080`
- `LOGIN_URL` para a tela de login, com padrão `http://localhost:8080/login.html`
- `BROWSER` para o navegador Selenium, com padrão `edge`

## Comandos de execucao

```bash
robot api_tests.robot
robot web_tests.robot
```
