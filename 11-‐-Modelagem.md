## 1. Organização

Os casos de teste foram modelados utilizando técnicas de teste de caixa preta:

- **Partição de Equivalência**
- **Análise de Valor de Borda**
- **Tabela de Decisão**

Cada caso de teste está documentado em uma seção própria.

---

## 2. Casos de Teste

---

### TC01 — Partição de Equivalência (Confirmação de Dose)

- **Tipo:** Aceite  
- **Técnica:** Partição de Equivalência  

**Descrição:** Validar confirmação de dose dentro e fora da janela permitida.

**Pré-condições:**
- Existe uma dose agendada

**Entradas:**
- Horário dentro da janela (válido)
- Horário fora da janela (inválido)

**Passos:**
1. Acessar painel de doses
2. Tentar confirmar a dose

**Resultado Esperado:**
- Dentro da janela → confirmação aceita
- Fora da janela → confirmação rejeitada

---

### TC02 — Partição de Equivalência (Cadastro de Medicamento)

- **Tipo:** Aceite  
- **Técnica:** Partição de Equivalência  

**Descrição:** Validar cadastro com campos obrigatórios preenchidos e ausentes.

**Entradas:**
- Dados completos (válido)
- Falta de horário (inválido)

**Resultado Esperado:**
- Dados completos → cadastro realizado
- Dados incompletos → erro exibido

---

### TC03 — Análise de Valor de Borda (Janela de Confirmação)

- **Tipo:** Controle de Falha  
- **Técnica:** Valor de Borda  

**Descrição:** Validar limites da janela de confirmação de dose.

**Entradas:**
- 30 min antes
- 29 min antes
- horário exato
- 30 min depois
- 31 min depois

**Resultado Esperado:**
- Dentro do limite → aceito
- Fora do limite → rejeitado

---

### TC04 — Análise de Valor de Borda (Envio de Alerta)

- **Tipo:** Controle de Falha  
- **Técnica:** Valor de Borda  

**Descrição:** Validar disparo de alerta após atraso.

**Entradas:**
- 29 min após horário
- 30 min após horário
- 31 min após horário

**Resultado Esperado:**
- Antes de 30 min → sem alerta
- 30 min ou mais → alerta enviado

---

### TC05 — Tabela de Decisão (Processamento de Dose)

- **Tipo:** Aceite  
- **Técnica:** Tabela de Decisão  

**Condições:**
- Dose confirmada?
- Dentro da janela?
- Já confirmada anteriormente?

**Ações:**
- Aceitar confirmação
- Rejeitar confirmação
- Exibir mensagem de erro

---

### TC06 — Tabela de Decisão (Sistema de Alertas)

- **Tipo:** Controle de Falha  
- **Técnica:** Tabela de Decisão  

**Condições:**
- Dose confirmada?
- Tempo excedido?
- Sistema de notificação ativo?

**Ações:**
- Enviar alerta
- Não enviar alerta
- Registrar falha

---

## 3. Considerações

- Foram definidos pelo menos dois casos de teste para cada técnica exigida.
- Os testes cobrem tanto cenários de sucesso quanto de falha.
- A modelagem permite rastreabilidade com requisitos e modos de falha definidos anteriormente.