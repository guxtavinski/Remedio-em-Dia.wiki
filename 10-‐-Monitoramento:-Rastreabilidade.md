# Monitoramento: Rastreabilidade

## 1. Objetivo

A matriz de rastreabilidade tem como objetivo garantir a cobertura entre requisitos funcionais e modos de falha identificados, permitindo o acompanhamento do estado dos testes de aceite e dos testes de controle de falha no sistema **Remédio em Dia**.

---

## 2. Identificadores

Para organização e rastreabilidade, foram definidos os seguintes identificadores:

- **Requisitos Funcionais:** RF01, RF02, ..., RF12  
- **Modos de Falha:** F1, F2, ..., F15  
- **Testes de Aceite:** T1, T2, ..., T15  
- **Testes de Controle de Falha:** TF1, TF2, ..., TF15  

---

## 3. Estados dos Testes

Os testes são classificados de acordo com os seguintes estados:

| Código | Descrição |
|--------|----------|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |

---

## 4. Matriz de Rastreabilidade

A tabela abaixo apresenta a relação entre testes, requisitos e modos de falha.

| Teste | RF07 | RF08 | RF09 | F1 | F4 | F7 |
|------|------|------|------|----|----|----|
| T1 | A | - | - | - | - | - |
| T2 | - | A | - | - | - | - |
| T3 | - | - | A | - | - | - |
| T4 | C | - | - | - | - | - |
| T5 | - | C | - | - | - | - |
| T6 | - | - | C | - | - | - |
| T7 | I | - | - | - | - | - |
| T8 | - | I | - | - | - | - |
| T9 | - | - | I | - | - | - |
| T10 | A | - | - | - | - | - |
| T11 | - | A | - | - | - | - |
| T12 | - | - | A | - | - | - |
| T13 | P | - | - | - | - | - |
| T14 | - | P | - | - | - | - |
| T15 | - | - | P | - | - | - |
| TF1 | - | - | - | A | - | - |
| TF2 | - | - | - | - | A | - |
| TF3 | - | - | - | - | - | A |
| TF4 | - | - | - | C | - | - |
| TF5 | - | - | - | - | C | - |
| TF6 | - | - | - | - | - | C |
| TF7 | - | - | - | I | - | - |
| TF8 | - | - | - | - | I | - |
| TF9 | - | - | - | - | - | I |
| TF10 | - | - | - | A | - | - |
| TF11 | - | - | - | - | A | - |
| TF12 | - | - | - | - | - | A |
| TF13 | - | - | - | P | - | - |
| TF14 | - | - | - | - | P | - |
| TF15 | - | - | - | - | - | P |

---

## 5. Considerações

- Cada teste de aceite está diretamente relacionado a pelo menos um requisito funcional.
- Cada teste de controle de falha está associado a um ou mais modos de falha identificados na análise FMEA.
- A matriz permite identificar rapidamente lacunas de cobertura e o estado atual da implementação dos testes.
- A atualização contínua desta matriz é essencial para o monitoramento da qualidade do sistema.