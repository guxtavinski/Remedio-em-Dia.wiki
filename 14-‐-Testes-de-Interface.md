# TESTE DE INTERFACE WEB – PARTICIONAMENTO DE EQUIVALÊNCIA

## Interface

Tela de Login – Remédio em Dia

---

# Modelagem – Particionamento de Equivalência

## Funcionalidade

Login de usuário

### Partições de Equivalência – E-mail e Senha

| Índice | Partição | Descrição | Resultado Esperado |
|----------|----------|----------|----------|
| P1 | E-mail inválido | E-mail sem formato válido | E-mail inválido |
| P2 | E-mail válido não cadastrado | E-mail com formato válido, mas inexistente na base | Credenciais inválidas |
| P3 | E-mail válido e cadastrado | E-mail existente na base | Depende da senha |
| P4 | Senha incorreta | Senha não correspondente ao usuário informado | Credenciais inválidas |
| P5 | Senha correta | Senha correspondente ao usuário informado | Login realizado com sucesso |

---

# Casos de Teste Derivados das Partições de Equivalência

## CT01 – Validação da Partição P1

| Campo | Valor |
|---------|---------|
| E-mail | joaoemail.com |
| Senha | senha123 |

**Resultado esperado:**

E-mail inválido

---

## CT02 – Validação da Partição P2

| Campo | Valor |
|---------|---------|
| E-mail | naoexiste@email.com |
| Senha | senha123 |

**Resultado esperado:**

Credenciais inválidas

---

## CT03 – Validação das Partições P3 e P5

| Campo | Valor |
|---------|---------|
| E-mail | joao@email.com |
| Senha | senha123 |

**Resultado esperado:**

Login realizado com sucesso

---

## CT04 – Validação da Partição P4

| Campo | Valor |
|---------|---------|
| E-mail | joao@email.com |
| Senha | senhaerrada |

**Resultado esperado:**

Credenciais inválidas

---

# Implementação – Robot Framework com SeleniumLibrary

## Suite de Teste – login.robot

Arquivos disponíveis no repositório:

- [login.robot](https://github.com/guxtavinski/Remedio-em-Dia/blob/main/login.robot)
- [login.html](https://github.com/guxtavinski/Remedio-em-Dia/blob/main/login.html)

### Comando de execução

```bash
robot login.robot
```

# Resultados da Execução

## Ambiente de Testes

| Item | Valor |
|--------|--------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Microsoft Edge |
| Ambiente | Localhost |
| URL | http://localhost:8080/login.html |
| Data de execução | 18/06/2026 |

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|--------------|--------------------|------------------|---------|
| CT01 — E-mail inválido | Email invalido | Email invalido | Aprovado |
| CT02 — E-mail não cadastrado | Credenciais invalidas | Credenciais invalidas | Aprovado |
| CT03 — Login com sucesso | Login realizado com sucesso | Login realizado com sucesso | Aprovado |
| CT04 — Senha incorreta | Credenciais invalidas | Credenciais invalidas | Aprovado |

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|----------|------------|------|
| report.html | Resumo executivo da execução dos testes | [Abrir](https://github.com/guxtavinski/Remedio-em-Dia/blob/main/report.html) |
| log.html | Log detalhado da execução dos testes | [Abrir](https://github.com/guxtavinski/Remedio-em-Dia/blob/main/log.html) |
| output.xml | Resultado bruto da execução dos testes | [Abrir](https://github.com/guxtavinski/Remedio-em-Dia/blob/main/output.xml) |

### Comando de execução utilizado

```bash
robot login.robot
```

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|----------------|-----------|------------|
| 4 | 4 | 0 |

## Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.

Foram validados os principais cenários de autenticação da aplicação por meio da técnica de Partição de Equivalência:

- CT01 — E-mail com formato inválido;
- CT02 — E-mail válido não cadastrado;
- CT03 — Login com credenciais válidas;
- CT04 — Senha incorreta.

Todos os casos de teste foram aprovados durante a execução, demonstrando que a interface implementada atende aos comportamentos definidos na modelagem dos testes.