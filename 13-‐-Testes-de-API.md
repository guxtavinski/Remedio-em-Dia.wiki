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

# Teste 02 – API de Cadastro de Medicamentos

## MODELAGEM – TABELA DE DECISÃO

### Endpoint

`POST /medicamentos`

### Técnica Utilizada

**Tabela de Decisão**

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 |
|------------------|------|------|------|------|------|------|
| R1 – Nome preenchido | S | N | S | S | S | N |
| R2 – Dose preenchida | S | S | N | S | S | N |
| R3 – Horário preenchido | S | S | S | N | S | N |
| R4 – Data de início preenchida | S | S | S | S | N | N |
| Resultado esperado | Cadastro realizado com sucesso | Nome obrigatório | Dose obrigatória | Horário obrigatório | Data de início obrigatória | Campos obrigatórios não preenchidos |

### Casos de Teste

#### CT01 – Todos os campos preenchidos

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "08:00",
  "dataInicio": "2026-06-17"
}
```

**Resultado esperado**

```
Cadastro realizado com sucesso
```

---

#### CT02 – Nome ausente

```json
{
  "nome": "",
  "dose": "500mg",
  "horario": "08:00",
  "dataInicio": "2026-06-17"
}
```

**Resultado esperado**

```
Nome obrigatório
```

---

#### CT03 – Dose ausente

```json
{
  "nome": "Paracetamol",
  "dose": "",
  "horario": "08:00",
  "dataInicio": "2026-06-17"
}
```

**Resultado esperado**

```
Dose obrigatória
```

---

#### CT04 – Horário ausente

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "",
  "dataInicio": "2026-06-17"
}
```

**Resultado esperado**

```
Horário obrigatório
```

---

#### CT05 – Data de início ausente

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "08:00",
  "dataInicio": ""
}
```

**Resultado esperado**

```
Data de início obrigatória
```

---

#### CT06 – Todos os campos ausentes

```json
{
  "nome": "",
  "dose": "",
  "horario": "",
  "dataInicio": ""
}
```

**Resultado esperado**

```
Campos obrigatórios não preenchidos
```

---

# DOCUMENTAÇÃO DO CADASTRO DE MEDICAMENTOS

## Endpoint

`POST /medicamentos`

## Descrição

Responsável pelo cadastro de medicamentos associados ao perfil de um idoso. Exige que todos os campos obrigatórios estejam preenchidos para realizar o registro.

## Requisição

### Headers

| Header | Valor |
|----------|----------|
| Content-Type | application/json |
| Authorization | Bearer {token} |

### Body

```json
{
  "nome": "string",
  "dose": "string",
  "horario": "HH:MM",
  "dataInicio": "YYYY-MM-DD"
}
```

## Respostas

### 201 – Cadastro realizado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Cadastro realizado com sucesso",
  "dados": {
    "idMedicamento": "m1n2o3p4",
    "nome": "Paracetamol",
    "dose": "500mg",
    "horario": "08:00",
    "dataInicio": "2026-06-17"
  }
}
```

### 400 – Nome obrigatório

```json
{
  "status": "erro",
  "mensagem": "Nome obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-17T10:15:30Z"
}
```

### 400 – Dose obrigatória

```json
{
  "status": "erro",
  "mensagem": "Dose obrigatória",
  "codigoErro": "DOSE_OBRIGATORIA",
  "timestamp": "2026-06-17T10:15:30Z"
}
```

### 400 – Horário obrigatório

```json
{
  "status": "erro",
  "mensagem": "Horário obrigatório",
  "codigoErro": "HORARIO_OBRIGATORIO",
  "timestamp": "2026-06-17T10:15:30Z"
}
```

### 400 – Data de início obrigatória

```json
{
  "status": "erro",
  "mensagem": "Data de início obrigatória",
  "codigoErro": "DATA_INICIO_OBRIGATORIA",
  "timestamp": "2026-06-17T10:15:30Z"
}
```

### 400 – Campos obrigatórios não preenchidos

```json
{
  "status": "erro",
  "mensagem": "Campos obrigatórios não preenchidos",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-06-17T10:15:30Z"
}
```

### 401 – Não autorizado

```json
{
  "status": "erro",
  "mensagem": "Token inválido ou ausente",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-17T10:15:30Z"
}
```

---

# IMPLEMENTAÇÃO NO POSTMAN

## Endpoint

```http
POST http://localhost:8080/medicamentos
```

### Configuração padrão da requisição

#### Headers

| Key | Value |
|-------|-------|
| Content-Type | application/json |
| Authorization | Bearer token-ficticio-para-testes |

#### Autenticação

Endpoint protegido com Bearer Token, exigindo token JWT obtido pelo `POST /login`.

---

## CT01 – Todos os campos preenchidos

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "08:00",
  "dataInicio": "2026-06-17"
}
```

### Tests

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Cadastro realizado com sucesso");
});
```

---

## CT02 – Nome ausente

### Body (Request)

```json
{
  "nome": "",
  "dose": "500mg",
  "horario": "08:00",
  "dataInicio": "2026-06-17"
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de nome obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Nome obrigatório");
});
```

---

## CT03 – Dose ausente

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "",
  "horario": "08:00",
  "dataInicio": "2026-06-17"
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de dose obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Dose obrigatória");
});
```

---

## CT04 – Horário ausente

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "",
  "dataInicio": "2026-06-17"
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de horário obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Horário obrigatório");
});
```

---

## CT05 – Data de início ausente

### Body (Request)

```json
{
  "nome": "Paracetamol",
  "dose": "500mg",
  "horario": "08:00",
  "dataInicio": ""
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de data de início obrigatória", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de início obrigatória");
});
```

---

## CT06 – Todos os campos ausentes

### Body (Request)

```json
{
  "nome": "",
  "dose": "",
  "horario": "",
  "dataInicio": ""
}
```

### Tests

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos obrigatórios", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Campos obrigatórios não preenchidos");
});
```

---

# RELATÓRIO DE EXECUÇÃO DE TESTES – API DE CADASTRO DE MEDICAMENTOS

## Endpoint testado

`POST /medicamentos`

## Ambiente de testes

- Ferramenta: Postman
- Ambiente: Local (localhost)
- Base URL: `http://localhost:8080`
- Data de execução: 18/06/2026

## Casos de Teste e Evidências

### CT01 – Todos os campos preenchidos

**Resultado esperado:** 201 – Cadastro realizado com sucesso  
**Resultado obtido:** 201 – Cadastro realizado com sucesso  
**Status:** Aprovado

#### Evidência

```json
{
  "status": "sucesso",
  "mensagem": "Cadastro realizado com sucesso",
  "dados": {
    "idMedicamento": "m1n2o3p4",
    "nome": "Paracetamol",
    "dose": "500mg",
    "horario": "08:00",
    "dataInicio": "2026-06-17"
  }
}
```

### CT02 – Nome ausente

**Resultado esperado:** 400 – Nome obrigatório  
**Resultado obtido:** 400 – Nome obrigatório  
**Status:** Aprovado

```json
{
  "status": "erro",
  "mensagem": "Nome obrigatório",
  "codigoErro": "NOME_OBRIGATORIO",
  "timestamp": "2026-06-18T10:47:41.222Z"
}
```

### CT03 – Dose ausente

**Resultado esperado:** 400 – Dose obrigatória  
**Resultado obtido:** 400 – Dose obrigatória  
**Status:** Aprovado

```json
{
  "status": "erro",
  "mensagem": "Dose obrigatória",
  "codigoErro": "DOSE_OBRIGATORIA",
  "timestamp": "2026-06-18T10:49:37.936Z"
}
```

### CT04 – Horário ausente

**Resultado esperado:** 400 – Horário obrigatório  
**Resultado obtido:** 400 – Horário obrigatório  
**Status:** Aprovado

```json
{
  "status": "erro",
  "mensagem": "Horário obrigatório",
  "codigoErro": "HORARIO_OBRIGATORIO",
  "timestamp": "2026-06-18T10:50:15.572Z"
}
```

### CT05 – Data de início ausente

**Resultado esperado:** 400 – Data de início obrigatória  
**Resultado obtido:** 400 – Data de início obrigatória  
**Status:** Aprovado

```json
{
  "status": "erro",
  "mensagem": "Data de início obrigatória",
  "codigoErro": "DATA_INICIO_OBRIGATORIA",
  "timestamp": "2026-06-18T10:50:52.724Z"
}
```

### CT06 – Todos os campos ausentes

**Resultado esperado:** 400 – Campos obrigatórios não preenchidos  
**Resultado obtido:** 400 – Campos obrigatórios não preenchidos  
**Status:** Aprovado

```json
{
  "status": "erro",
  "mensagem": "Campos obrigatórios não preenchidos",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-06-18T10:51:42.498Z"
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 6 | 6 | 0 |

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /medicamentos`, sem divergências entre resultado obtido e resultado esperado. O endpoint respondeu corretamente a todas as combinações de condições definidas na tabela de decisão.