# Teste 03 - Interface Web de Login

## Modelagem de Teste Web - Tabela de Decisao

### Interface

```text
Tela de Login - Remedio em Dia
```

### Tabela de Decisao

| Condicao / Regra | WEB CT01 | WEB CT02 | WEB CT03 | WEB CT04 | WEB CT05 | WEB CT06 | WEB CT07 | WEB CT08 |
|------------------|----------|----------|----------|----------|----------|----------|----------|----------|
| R1 - E-mail preenchido | S | S | S | S | N | S | N | S |
| R2 - E-mail com formato valido | N | S | S | S | N | S | N | N |
| R3 - E-mail cadastrado | N | N | S | S | N | S | N | N |
| R4 - Senha preenchida | S | S | S | S | S | N | N | S |
| R5 - Senha correta | N | N | S | N | N | N | N | N |
| Resultado esperado | Email invalido | Credenciais invalidas | Login realizado com sucesso | Credenciais invalidas | Email invalido | Credenciais invalidas | Email invalido | Email invalido |

## Casos de Teste Derivados da Tabela de Decisao

### WEB CT01 - Validacao da Regra R2

| Campo | Valor |
|-------|-------|
| E-mail | `joaoemail.com` |
| Senha | `senha123` |

Resultado esperado:

```text
Email invalido
```

### WEB CT02 - Validacao da Regra R3

| Campo | Valor |
|-------|-------|
| E-mail | `naoexiste@email.com` |
| Senha | `senha123` |

Resultado esperado:

```text
Credenciais invalidas
```

### WEB CT03 - Validacao das Regras R1, R2, R3, R4 e R5

| Campo | Valor |
|-------|-------|
| E-mail | `joao@email.com` |
| Senha | `senha123` |

Resultado esperado:

```text
Login realizado com sucesso
```

### WEB CT04 - Validacao da Regra R5

| Campo | Valor |
|-------|-------|
| E-mail | `joao@email.com` |
| Senha | `senhaerrada` |

Resultado esperado:

```text
Credenciais invalidas
```

### WEB CT05 - Validacao da Regra R1

| Campo | Valor |
|-------|-------|
| E-mail | vazio |
| Senha | `senha123` |

Resultado esperado:

```text
Email invalido
```

### WEB CT06 - Validacao da Regra R4

| Campo | Valor |
|-------|-------|
| E-mail | `joao@email.com` |
| Senha | vazio |

Resultado esperado:

```text
Credenciais invalidas
```

### WEB CT07 - Validacao das Regras R1 e R4

| Campo | Valor |
|-------|-------|
| E-mail | vazio |
| Senha | vazio |

Resultado esperado:

```text
Email invalido
```

### WEB CT08 - Validacao da Regra R2

| Campo | Valor |
|-------|-------|
| E-mail | `"   "` |
| Senha | `senha123` |

Resultado esperado:

```text
Email invalido
```

---

## Implementacao - Robot Framework com SeleniumLibrary

### Suite de Teste - web_tests.robot

```robot
*** Settings ***
Library    SeleniumLibrary
Suite Setup       Abrir navegador
Test Setup        Dado que o usuario acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}            %{LOGIN_URL=http://localhost:8080/login.html}
${BROWSER}        %{BROWSER=edge}
${EMAIL_VALIDO}   joao@email.com
${SENHA_VALIDA}   senha123
${EMAIL_INVALIDO}             joaoemail.com
${EMAIL_NAO_CADASTRADO}       naoexiste@email.com
${SENHA_INVALIDA}             senhaerrada
${EMAIL_EM_BRANCO}            ${SPACE}${SPACE}${SPACE}

${INPUT_EMAIL}    id=email
${INPUT_SENHA}    id=senha
${BOTAO_LOGIN}    id=btnLogin
${MENSAGEM}       id=mensagem

*** Test Cases ***
WEB CT01 - Deve Validar Email Em Formato Invalido
    Dado que o usuario informa o email    ${EMAIL_INVALIDO}
    E informa a senha                     ${SENHA_VALIDA}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Email invalido

WEB CT02 - Deve Validar Email Nao Cadastrado
    Dado que o usuario informa o email    ${EMAIL_NAO_CADASTRADO}
    E informa a senha                     ${SENHA_VALIDA}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Credenciais invalidas

WEB CT03 - Deve Realizar Login Com Sucesso
    Dado que o usuario informa o email    ${EMAIL_VALIDO}
    E informa a senha                     ${SENHA_VALIDA}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Login realizado com sucesso

WEB CT04 - Deve Validar Senha Incorreta
    Dado que o usuario informa o email    ${EMAIL_VALIDO}
    E informa a senha                     ${SENHA_INVALIDA}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Credenciais invalidas

WEB CT05 - Deve Validar Email Vazio
    Dado que o usuario informa o email    ${EMPTY}
    E informa a senha                     ${SENHA_VALIDA}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Email invalido

WEB CT06 - Deve Validar Senha Vazia
    Dado que o usuario informa o email    ${EMAIL_VALIDO}
    E informa a senha                     ${EMPTY}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Credenciais invalidas

WEB CT07 - Deve Validar Email E Senha Vazios
    Dado que o usuario informa o email    ${EMPTY}
    E informa a senha                     ${EMPTY}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Email invalido

WEB CT08 - Deve Validar Email Em Branco
    Dado que o usuario informa o email    ${EMAIL_EM_BRANCO}
    E informa a senha                     ${SENHA_VALIDA}
    Quando solicitar o login
    Entao o sistema deve apresentar a mensagem    Email invalido
```

## Arquivos de automacao

- [web_tests.robot](web_tests.robot)

## Comandos de execucao

```bash
robot web_tests.robot
```

---

## Resultados da Execucao

### Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Microsoft Edge |
| Ambiente | Localhost |
| URL | `http://localhost:8080/login.html` |
| Data de execucao | 18/06/2026 |

### Evidencias dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|------------------|--------|
| WEB CT01 - E-mail em formato invalido | Email invalido | Email invalido | Aprovado |
| WEB CT02 - E-mail nao cadastrado | Credenciais invalidas | Credenciais invalidas | Aprovado |
| WEB CT03 - Login com sucesso | Login realizado com sucesso | Login realizado com sucesso | Aprovado |
| WEB CT04 - Senha incorreta | Credenciais invalidas | Credenciais invalidas | Aprovado |
| WEB CT05 - E-mail vazio | Email invalido | Email invalido | Aprovado |
| WEB CT06 - Senha vazia | Credenciais invalidas | Credenciais invalidas | Aprovado |
| WEB CT07 - E-mail e senha vazios | Email invalido | Email invalido | Aprovado |
| WEB CT08 - E-mail em branco | Email invalido | Email invalido | Aprovado |

### Arquivos de Evidencia da Execucao

Os arquivos abaixo sao gerados automaticamente pelo Robot Framework apos a execucao da suite de testes:

| Arquivo | Descricao | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execucao dos testes | [Abrir report.html](report.html) |
| log.html | Log detalhado da execucao dos testes | [Abrir log.html](log.html) |
| output.xml | Resultado bruto da execucao dos testes | [Abrir output.xml](output.xml) |

### Comando de Execucao Utilizado

```bash
robot web_tests.robot
```

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 8 | 8 | 0 |

## Conclusao

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergencias entre os resultados esperados e os resultados obtidos.

Observacao: a interface atual (`login.html`) exibe mensagens sem acento, por isso os testes de interface validam exatamente o texto renderizado na tela.
