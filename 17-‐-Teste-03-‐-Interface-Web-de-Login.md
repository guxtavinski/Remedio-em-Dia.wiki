# Teste 03 - Interface Web de Login

## Modelagem de Teste Web - Tabela de Decisao

### Interface

```text
Tela de Login - Remedio em Dia
```

### Tabela de Decisao

| Condicao / Regra | WEB CT05 | WEB CT06 | WEB CT07 | WEB CT08 |
|------------------|----------|----------|----------|----------|
| R1 - E-mail preenchido | N | S | N | S |
| R2 - E-mail com formato valido | N | S | N | N |
| R3 - E-mail cadastrado | N | S | N | N |
| R4 - Senha preenchida | S | N | N | S |
| Resultado esperado | Email invalido | Credenciais invalidas | Email invalido | Email invalido |

## Casos de Teste Derivados da Tabela de Decisao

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
${EMAIL_EM_BRANCO}            ${SPACE}${SPACE}${SPACE}

${INPUT_EMAIL}    id=email
${INPUT_SENHA}    id=senha
${BOTAO_LOGIN}    id=btnLogin
${MENSAGEM}       id=mensagem

*** Test Cases ***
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
| 4 | 4 | 0 |

## Conclusao

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary validaram os novos cenarios da tela de login relacionados a campos vazios ou preenchidos apenas com espacos, sem divergencias entre os resultados esperados e os resultados obtidos.

Observacao: a interface atual (`login.html`) exibe mensagens sem acento, por isso os testes de interface validam exatamente o texto renderizado na tela.
