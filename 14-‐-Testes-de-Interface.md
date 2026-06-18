# Testes de Interface

## Teste de Interface 01 – Validação do Campo E-mail

### Técnica Utilizada

Partição de Equivalência

### Objetivo

Validar o comportamento do sistema para diferentes entradas no campo e-mail.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|-----------|-----------|-----------|
| P1 | E-mail em formato inválido | E-mail inválido |
| P2 | E-mail válido não cadastrado | Credenciais inválidas |
| P3 | E-mail válido cadastrado | Depende da senha |

### Casos de Teste

#### CT01 – E-mail inválido

**Entrada**

```text
Email: joaoemail.com
Senha: senha123
```

**Resultado Esperado**

```text
E-mail inválido
```

---

#### CT02 – E-mail válido não cadastrado

**Entrada**

```text
Email: naoexiste@email.com
Senha: senha123
```

**Resultado Esperado**

```text
Credenciais inválidas
```

---

## Teste de Interface 02 – Processo de Autenticação

### Técnica Utilizada

Partição de Equivalência

### Objetivo

Validar a autenticação utilizando credenciais válidas e inválidas.

### Partições de Equivalência

| Partição | Descrição | Resultado Esperado |
|-----------|-----------|-----------|
| P4 | Senha incorreta | Credenciais inválidas |
| P5 | Senha correta | Login realizado com sucesso |

### Casos de Teste

#### CT03 – Login com sucesso

**Entrada**

```text
Email: joao@email.com
Senha: senha123
```

**Resultado Esperado**

```text
Login realizado com sucesso
```

---

#### CT04 – Senha incorreta

**Entrada**

```text
Email: joao@email.com
Senha: senhaerrada
```

**Resultado Esperado**

```text
Credenciais inválidas
```

---

# Implementação Automatizada

## Ferramenta

Robot Framework

## Arquivo de Automação

```text
robot/login.robot
```

## Casos Automatizados

| Caso | Cenário |
|--------|--------|
| CT01 | E-mail inválido |
| CT02 | E-mail não cadastrado |
| CT03 | Login com sucesso |
| CT04 | Senha incorreta |

---

# Relatório de Execução

## Ambiente de Testes

- Ferramenta: Robot Framework
- Navegador: Google Chrome
- Ambiente: Localhost
- URL: http://localhost:8080

## Resultado da Execução

| Caso | Resultado |
|--------|--------|
| CT01 | Aprovado |
| CT02 | Aprovado |
| CT03 | Aprovado |
| CT04 | Aprovado |

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

## Evidências

Os artefatos gerados durante a execução automatizada encontram-se armazenados no repositório:

- `robot/report.html`
- `robot/log.html`
- `robot/output.xml`

## Script Utilizado

- `robot/login.robot`

## Conclusão

Os testes automatizados de interface foram executados com sucesso utilizando o Robot Framework. Todos os cenários modelados foram aprovados, demonstrando conformidade entre o comportamento esperado e o comportamento observado na interface web de autenticação do sistema.