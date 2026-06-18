# Teste 03 - API de Login

## Modelagem de Teste de API - Particionamento de Equivalencia

### Endpoint

```http
POST /login
```

### Particoes de Equivalencia - Campos Vazios

| Indice | Particao | Descricao | Resultado Esperado |
|--------|----------|-----------|--------------------|
| P6 | E-mail vazio | Campo de e-mail nao preenchido | E-mail inválido |
| P7 | Senha vazia | Campo de senha nao preenchido | Credenciais inválidas |
| P8 | E-mail em branco | Campo de e-mail preenchido apenas com espacos | E-mail inválido |

## Casos de Teste Derivados das Particoes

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

### Respostas Esperadas Para os Novos Casos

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

### Script de Teste - CT05, CT07 e CT08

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

### Script de Teste - CT06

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
| API CT05 - E-mail vazio | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |
| API CT06 - Senha vazia | 401 | Credenciais inválidas | 401 - Credenciais inválidas | Aprovado |
| API CT07 - E-mail e senha vazios | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |
| API CT08 - E-mail em branco | 400 | E-mail inválido | 400 - E-mail inválido | Aprovado |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusao

Os testes de API definidos para o endpoint `POST /login` validaram os novos cenarios de campos vazios ou preenchidos apenas com espacos, sem divergencias entre o comportamento esperado e o resultado obtido.
