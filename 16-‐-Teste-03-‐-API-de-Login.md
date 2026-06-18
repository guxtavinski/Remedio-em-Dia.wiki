# Teste 03 - API de Login

## Modelagem de Teste de API - Particionamento de Equivalencia

### Endpoint

```http
POST /login
```

### Particoes de Equivalencia - E-mail e Senha

| Indice | Particao | Descricao | Resultado Esperado |
|--------|----------|-----------|--------------------|
| P1 | E-mail em formato invalido | E-mail sem `@` ou sem dominio valido | E-mail inválido |
| P2 | E-mail valido nao cadastrado | E-mail com formato correto, mas inexistente na base | Credenciais inválidas |
| P3 | E-mail valido cadastrado | E-mail existente na base de usuarios | Depende da senha |
| P4 | Senha correta | Senha correspondente ao e-mail cadastrado | Login realizado com sucesso |
| P5 | Senha incorreta | Senha diferente da senha cadastrada para o usuario | Credenciais inválidas |
| P6 | E-mail vazio | Campo de e-mail nao preenchido | E-mail inválido |
| P7 | Senha vazia | Campo de senha nao preenchido | Credenciais inválidas |
| P8 | E-mail em branco | Campo de e-mail preenchido apenas com espacos | E-mail inválido |

## Casos de Teste Derivados das Particoes

### API CT01 - Particao P1: E-mail em formato invalido

```json
{
  "email": "joaoemail.com",
  "senha": "senha123"
}
```

Resultado esperado:

```text
E-mail inválido
```

### API CT02 - Particao P2: E-mail valido nao cadastrado

```json
{
  "email": "naoexiste@email.com",
  "senha": "senha123"
}
```

Resultado esperado:

```text
Credenciais inválidas
```

### API CT03 - Particoes P3 e P4: Login com sucesso

```json
{
  "email": "joao@email.com",
  "senha": "senha123"
}
```

Resultado esperado:

```text
Login realizado com sucesso
```

### API CT04 - Particoes P3 e P5: Senha incorreta

```json
{
  "email": "joao@email.com",
  "senha": "senhaerrada"
}
```

Resultado esperado:

```text
Credenciais inválidas
```

### API CT05 - Particao P6: E-mail vazio

```json
{
  "email": "",
  "senha": "senha123"
}
```

Resultado esperado:

```text
E-mail inválido
```

### API CT06 - Particao P7: Senha vazia

```json
{
  "email": "joao@email.com",
  "senha": ""
}
```

Resultado esperado:

```text
Credenciais inválidas
```

### API CT07 - Particoes P6 e P7: E-mail e senha vazios

```json
{
  "email": "",
  "senha": ""
}
```

Resultado esperado:

```text
E-mail inválido
```

### API CT08 - Particao P8: E-mail em branco

```json
{
  "email": "   ",
  "senha": "senha123"
}
```

Resultado esperado:

```text
E-mail inválido
```

---

## Documentacao do Endpoint

### Recurso

```http
POST http://localhost:8080/login
```

### Objetivo

Validar as credenciais de acesso do usuario por meio de e-mail e senha.

### Cabecalhos

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

### Corpo da Requisicao

```json
{
  "email": "string",
  "senha": "string"
}
```

### Respostas Esperadas

#### 200 - Login realizado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "jwt",
    "idUsuario": "id-do-usuario",
    "perfil": "familiar_responsavel"
  }
}
```

#### 400 - E-mail inválido

```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO"
}
```

#### 401 - Credenciais inválidas

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS"
}
```

---

## Implementacao do Teste no Postman

### Configuracao Inicial

1. Abrir o Postman.
2. Criar uma nova Collection chamada `Teste 03 - API de Login`.
3. Criar uma variavel de ambiente:

| Variavel | Valor |
|----------|-------|
| `base_url` | `http://localhost:8080` |

4. Criar uma requisicao para cada caso de teste.
5. Configurar o metodo como `POST`.
6. Informar a URL:

```http
{{base_url}}/login
```

7. Na aba `Headers`, adicionar:

| Chave | Valor |
|-------|-------|
| Content-Type | application/json |

8. Na aba `Body`, selecionar `raw` e `JSON`.
9. Inserir o corpo JSON correspondente ao caso de teste.
10. Na aba `Tests`, adicionar as validacoes do caso.

### Script de Teste - CT01, CT05, CT07 e CT08

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de e-mail inválido", function () {
    const json = pm.response.json();
    pm.expect(json.status).to.eql("erro");
    pm.expect(json.mensagem).to.eql("E-mail inválido");
    pm.expect(json.codigoErro).to.eql("EMAIL_INVALIDO");
});
```

### Script de Teste - CT02, CT04 e CT06

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    const json = pm.response.json();
    pm.expect(json.status).to.eql("erro");
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
    pm.expect(json.codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

### Script de Teste - CT03

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    const json = pm.response.json();
    pm.expect(json.status).to.eql("sucesso");
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
    pm.expect(json.dados).to.exist;
});
```

---

## Arquivos de automacao

- [api_tests.robot](api_tests.robot)

## Comandos de execucao

```bash
robot api_tests.robot
```

---

## Resultados dos Testes de API

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | `http://localhost:8080` |
| Endpoint | `POST /login` |
| Data de execucao | 18/06/2026 |

### Evidencias dos Casos de Teste

| Caso de Teste | Status Esperado | Mensagem Esperada | Resultado Obtido | Status |
|---------------|-----------------|-------------------|------------------|--------|
| API CT01 - E-mail em formato invalido | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |
| API CT02 - E-mail nao cadastrado | 401 | Credenciais inválidas | 401 - Credenciais inválidas | Aprovado |
| API CT03 - Login com sucesso | 200 | Login realizado com sucesso | 200 - Login realizado com sucesso | Aprovado |
| API CT04 - Senha incorreta | 401 | Credenciais inválidas | 401 - Credenciais inválidas | Aprovado |
| API CT05 - E-mail vazio | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |
| API CT06 - Senha vazia | 401 | Credenciais inválidas | 401 - Credenciais inválidas | Aprovado |
| API CT07 - E-mail e senha vazios | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |
| API CT08 - E-mail em branco | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 8 | 8 | 0 |

## Conclusao

Os testes de API definidos para o endpoint `POST /login` apresentaram conformidade com os resultados esperados. Os cenarios validaram e-mail invalido, e-mail nao cadastrado, login com sucesso, senha incorreta, campos vazios e e-mail em branco, sem divergencias entre o comportamento esperado e o resultado obtido.
