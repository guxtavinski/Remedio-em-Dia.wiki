
# Testes Automatizados - API e Interface Web

---

# Modelagem dos Testes de API

## Endpoint: Convite de Cuidador

### Endpoint

```http
POST /convites
```

### Particionamento de Equivalência

| Índice | Partição                      | Descrição                                     | Resultado Esperado          |
| ------ | ----------------------------- | --------------------------------------------- | --------------------------- |
| P1     | E-mail válido e não vinculado | E-mail correto e ainda não associado ao idoso | Convite enviado com sucesso |
| P2     | E-mail inválido               | E-mail sem @ ou domínio                       | Erro de validação           |
| P3     | Cuidador já vinculado         | E-mail já associado ao perfil do idoso        | Operação recusada           |

---

### CT01 - Convite de cuidador com sucesso

#### Requisição

```json
{
  "idosoId": "idoso-001",
  "email": "cuidador@email.com"
}
```

#### Resultado Esperado

```text
Convite enviado com sucesso
```

---

### CT02 - Cuidador já vinculado

#### Requisição

```json
{
  "idosoId": "idoso-001",
  "email": "cuidador.ja.vinculado@email.com"
}
```

#### Resultado Esperado

```text
Este cuidador já está vinculado ao perfil
```

---

# Endpoint: Confirmação de Dose

### Endpoint

```http
POST /doses/{idDose}/confirmar
```

## Tabela de Decisão

| Condição / Regra             | CT03            | CT04               | CT05           |
| ---------------------------- | --------------- | ------------------ | -------------- |
| Dose pendente?               | Sim             | Não                | Sim            |
| Dentro da janela de horário? | Sim             | Sim                | Não            |
| Cuidador vinculado?          | Sim             | Sim                | Sim            |
| Resultado esperado           | Dose confirmada | Dose já confirmada | Fora da janela |

---

### CT03 - Confirmação com sucesso

#### Requisição

```json
{
  "cuidadorId": "cuidador-001"
}
```

#### Resultado Esperado

```text
Dose confirmada com sucesso
```

---

### CT04 - Dose já confirmada

#### Requisição

```json
{
  "cuidadorId": "cuidador-002"
}
```

#### Resultado Esperado

```text
Esta dose já foi confirmada
```

---

### CT05 - Fora da Janela Permitida

#### Requisição

```json
{
  "cuidadorId": "cuidador-003"
}
```

#### Resultado Esperado

```text
Fora da janela permitida para confirmação
```

---

# Evidências da API

## Evidência do Endpoint POST /convites

### Requisição

```http
POST http://localhost:8080/convites
```

### Resposta

**Status:** `201 Created`

```json
{
  "status": "sucesso",
  "mensagem": "Convite enviado com sucesso",
  "dados": {
    "email": "cuidador@email.com",
    "statusConvite": "Convite pendente"
  }
}
```

---

## Evidência do Endpoint POST /doses/{idDose}/confirmar

### Requisição

```http
POST http://localhost:8080/doses/dose-001/confirmar
```

### Resposta

**Status:** `409 Conflict`

```json
{
  "status": "erro",
  "mensagem": "Esta dose já foi confirmada",
  "codigoErro": "DOSE_JA_CONFIRMADA"
}
```

---

# Modelagem dos Testes de Interface Web

| ID       | Funcionalidade                    | Requisito   | Resultado Esperado                              |
| -------- | --------------------------------- | ----------- | ----------------------------------------------- |
| WEB CT01 | Enviar convite para cuidador      | RF04 / HU03 | Mensagem de sucesso e status "Convite pendente" |
| WEB CT02 | Visualizar painel de doses do dia | RF06 / HU06 | Medicamento, horário e status visíveis          |

---

## Documentação da Interface Web

### Tela de Cuidadores

Permite informar o e-mail de um cuidador e enviar convite para participação no cuidado do idoso.

### Tela do Painel

Exibe as doses previstas para o dia, contendo:

* Nome do medicamento;
* Horário da dose;
* Status atualizado da medicação.

---

# Implementação dos Testes com Robot Framework

## Tecnologias Utilizadas

### API

* Robot Framework
* RequestsLibrary

### Interface Web

* Robot Framework
* SeleniumLibrary

---

# Execução dos Testes de API

## Comando

```bash
robot api_tests.robot
```

## Resultado

```text
Api Tests

API CT01 - Convite De Cuidador Com Email Valido      PASS
API CT02 - Confirmacao De Dose Ja Confirmada         PASS

---------------------------------------------------
Api Tests                                            PASS
2 tests, 2 passed, 0 failed

Output: output.xml
Log:    log.html
Report: report.html
```

---

# Execução dos Testes de Interface Web

## Comando

```bash
robot web_tests.robot
```

## Resultado

```text
Web Tests

WEB CT01 - Enviar Convite Para Cuidador              PASS
WEB CT02 - Visualizar Painel De Doses Do Dia         PASS

---------------------------------------------------
Web Tests                                            PASS
2 tests, 2 passed, 0 failed

Output: output.xml
Log:    log.html
Report: report.html
```

---

# Relatório de Execução

## Ambiente

| Item        | Valor                                          |
| ----------- | ---------------------------------------------- |
| Ferramenta  | Robot Framework                                |
| Bibliotecas | RequestsLibrary e SeleniumLibrary              |
| Ambiente    | Local                                          |
| Base API    | [http://localhost:8080/](http://localhost:8080) |
| Base Web    | [http://localhost:3000/](http://localhost:3000) |

---

## Resumo dos Resultados

| Métrica                 | Quantidade |
| ----------------------- | ---------- |
| Total de Testes         | 4          |
| Aprovados               | 4          |
| Reprovados              | 0          |
| Testes de API           | 2          |
| Testes de Interface Web | 2          |

---

# Conclusão

Foram elaborados testes automatizados utilizando **Robot Framework**, **RequestsLibrary** e **SeleniumLibrary**, cobrindo os principais fluxos de negócio relacionados ao gerenciamento de medicamentos e cuidadores.

Os cenários contemplaram:

* Convite de cuidador;
* Validação de cuidador já vinculado;
* Confirmação de dose;
* Visualização do painel de doses;
* Verificação das regras de negócio através de tabela de decisão;
* Validação das respostas da API;
* Validação da interface web.

Todos os testes executados obtiveram sucesso, totalizando:

```text
4 testes executados
4 testes aprovados
0 testes reprovados
```

---

**Autor:** Cauã Assunção