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

Arquivo disponível no repositório:

`/login.robot`

### Comando de execução

```bash
robot login.robot