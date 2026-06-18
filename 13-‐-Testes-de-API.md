# Teste 01 – API de Login

## MODELAGEM – PARTICIONAMENTO DE EQUIVALÊNCIA

### Endpoint

`POST /login`

### Técnica Utilizada

**Partição de Equivalência**

### Partições de Equivalência – E-mail e Senha

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Formato inválido | E-mail sem @ ou sem domínio | Erro de validação |
| P2 | Formato válido, mas não cadastrado | E-mail no formato correto, mas inexistente na base | Credenciais inválidas |
| P3 | Formato válido e cadastrado | E-mail no formato correto e existente na base | Depende da senha |
| P4 | Senha incorreta | Senha que não corresponde ao e-mail informado | Credenciais inválidas |
| P5 | Senha correta | Senha que corresponde ao e-mail informado | Login realizado |

### Casos de Teste

#### CT01 – Partição P1: Formato inválido

```json
{
  "email": "joaoemail.com",
  "senha": "senha123"
}
```

**Resultado esperado**

```
Formato de e-mail inválido
```

---

#### CT02 – Partição P2: E-mail válido não cadastrado

```json
{
  "email": "naoexiste@email.com",
  "senha": "senha123"
}
```

**Resultado esperado**

```
Credenciais inválidas
```

---

#### CT03 – Partição P3 + P5: Login com sucesso

```json
{
  "email": "joao@email.com",
  "senha": "senha123"
}
```

**Resultado esperado**

```
Login realizado com sucesso
```

---

#### CT04 – Partição P4: Senha incorreta

```json
{
  "email": "joao@email.com",
  "senha": "senhaerrada"
}
```

**Resultado esperado**

```
Credenciais inválidas
```

---

# DOCUMENTAÇÃO DA API – LOGIN

## Endpoint

`POST /login`

## Descrição

Responsável por autenticar usuários na plataforma. Valida as credenciais informadas e retorna um token JWT em caso de sucesso.

## Requisição

### Headers

| Header | Valor |
|----------|----------|
| Content-Type | application/json |

### Body

```json
{
  "email": "string",
  "senha": "string"
}
```

## Respostas

### 200 – Login realizado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "idUsuario": "a1b2c3d4",
    "perfil": "familiar_responsavel"
  }
}
```

### 400 – E-mail inválido

```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-16T10:15:30Z"
}
```

### 401 – Credenciais inválidas

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-16T10:15:30Z"
}
```

---

# IMPLEMENTAÇÃO NO POSTMAN

## Endpoint

```http
POST http://localhost:8080/login
```

### Configuração padrão da requisição

#### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |

#### Autenticação

Não aplicável.

---

## Caso de Teste 01 – E-mail com formato inválido

### Body (Request)

```json
{
  "email": "joaoemail.com",
  "senha": "senha123"
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de e-mail", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail inválido");
});
```

---

## Caso de Teste 02 – E-mail válido não cadastrado

### Body (Request)

```json
{
  "email": "naoexiste@email.com",
  "senha": "senha123"
}
```

### Tests

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

---

## Caso de Teste 03 – Login com sucesso

### Body (Request)

```json
{
  "email": "joao@email.com",
  "senha": "senha123"
}
```

### Tests

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});

pm.test("Token JWT presente na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.dados.token).to.be.a("string");
});
```

---

## Caso de Teste 04 – Senha incorreta

### Body (Request)

```json
{
  "email": "joao@email.com",
  "senha": "senhaerrada"
}
```

### Tests

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Credenciais inválidas");
});
```

---

# RELATÓRIO DE EXECUÇÃO DE TESTES – API DE LOGIN

## Endpoint testado

`POST /login`

## Ambiente de testes

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: `http://localhost:8080`
- Data de execução: 17/06/2026

## Casos de Teste e Evidências

### CT01 – E-mail com formato inválido

**Resultado esperado:** 400 – E-mail inválido  
**Resultado obtido:** 400 – E-mail inválido  
**Status:** Aprovado

#### Evidência

```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-17T14:18:41.641Z"
}
```

---

### CT02 – E-mail válido não cadastrado

**Resultado esperado:** 401 – Credenciais inválidas  
**Resultado obtido:** 401 – Credenciais inválidas  
**Status:** Aprovado

#### Evidência

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-17T14:20:22.662Z"
}
```

---

### CT03 – Login com sucesso

**Resultado esperado:** 200 – Login realizado com sucesso  
**Resultado obtido:** 200 – Login realizado com sucesso  
**Status:** Aprovado

#### Evidência

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "idUsuario": "a1b2c3d4",
    "perfil": "familiar_responsavel"
  }
}
```

---

### CT04 – Senha incorreta

**Resultado esperado:** 401 – Credenciais inválidas  
**Resultado obtido:** 401 – Credenciais inválidas  
**Status:** Aprovado

#### Evidência

```json
{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-06-17T14:23:40.298Z"
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /login`, sem divergências entre resultado obtido e resultado esperado. O endpoint respondeu corretamente a todas as partições de equivalência definidas na modelagem.