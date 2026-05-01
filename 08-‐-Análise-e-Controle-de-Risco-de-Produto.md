## 1. Objetivo

Realizar a análise de riscos do produto utilizando a técnica FMEA (Failure Mode and Effects Analysis), identificando modos de falha, seus efeitos, causas e ações de controle baseadas em testes.

---

## 2. Escopo

A análise considera exclusivamente falhas relacionadas ao **produto (software)**, desconsiderando aspectos de processo, gestão ou operação.

---

## 3. Tabela FMEA

| ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|----|--------|--------------|--------|--------|---|---|---|-----|------|
| F1 | Confirmar dose | Dupla confirmação | Dados inconsistentes | Falha de validação | 9 | 5 | 4 | 180 | Teste de concorrência |
| F2 | Confirmar dose | Não registra horário | Perda de rastreabilidade | Falha no backend | 8 | 4 | 3 | 96 | Teste de persistência |
| F3 | Confirmar dose | Usuário incorreto registrado | Auditoria inválida | Erro de sessão | 9 | 3 | 4 | 108 | Teste de autenticação |
| F4 | Alertas | Alerta não enviado | Dose não administrada | Falha no serviço de notificação | 10 | 4 | 6 | 240 | Teste de envio de alerta |
| F5 | Alertas | Alerta duplicado | Confusão para usuários | Loop de disparo | 6 | 5 | 5 | 150 | Teste de repetição |
| F6 | Painel | Status incorreto | Decisão errada | Dados desatualizados | 8 | 5 | 4 | 160 | Teste de atualização |
| F7 | Histórico | Registro ausente | Perda de controle | Falha de persistência | 10 | 3 | 5 | 150 | Teste de integridade |
| F8 | Histórico | Dados inconsistentes | Auditoria comprometida | Erro de mapeamento | 9 | 4 | 4 | 144 | Teste de consistência |
| F9 | Controle de acesso | Acesso indevido | Violação de segurança | Falha de autenticação | 10 | 2 | 6 | 120 | Teste de permissão |
| F10 | Controle de acesso | Bloqueio indevido | Usuário impedido de agir | Regra incorreta | 7 | 4 | 3 | 84 | Teste de autorização |
| F11 | Cadastro medicamento | Horário inválido aceito | Erro na rotina | Falha de validação | 8 | 5 | 4 | 160 | Teste de entrada |
| F12 | Cadastro medicamento | Dados não salvos | Perda de informação | Falha na API | 9 | 3 | 5 | 135 | Teste de persistência |
| F13 | Convite | Link inválido antes do prazo | Falha de acesso | Token incorreto | 7 | 3 | 4 | 84 | Teste de validade |
| F14 | Convite | Convite duplicado | Confusão no sistema | Falta de controle | 5 | 6 | 5 | 150 | Teste de duplicidade |
| F15 | Interface | Interface confusa | Erro do usuário | Problema de usabilidade | 6 | 7 | 4 | 168 | Teste de usabilidade |

---

## 4. Matriz FMEA (Severidade x Ocorrência)

Classificação dos riscos com base na Severidade (S) e Ocorrência (O):

- **Alta Severidade / Alta Ocorrência:**
  - F4 (Alerta não enviado)
  - F6 (Status incorreto)
  - F11 (Validação incorreta)

- **Alta Severidade / Baixa Ocorrência:**
  - F7 (Falha no histórico)
  - F9 (Acesso indevido)

- **Média Severidade:**
  - F5, F8, F14, F15

---

# Controle de Risco

## 1. Objetivo

Definir ações de controle baseadas em testes para mitigar os modos de falha identificados na análise FMEA.

---

## 2. Ações de Controle

### TF1 — Teste de concorrência na confirmação de dose
- **Descrição:** Simular múltiplos usuários tentando confirmar a mesma dose simultaneamente
- **Modo de Falha:** F1

---

### TF2 — Teste de persistência de dados
- **Descrição:** Validar se o horário da confirmação é corretamente armazenado no banco de dados
- **Modos de Falha:** F2, F7, F12

---

### TF3 — Teste de autenticação e sessão
- **Descrição:** Garantir que o usuário correto seja registrado na confirmação
- **Modo de Falha:** F3

---

### TF4 — Teste de envio de alertas
- **Descrição:** Verificar se o alerta é disparado após o tempo limite sem confirmação
- **Modo de Falha:** F4

---

### TF5 — Teste de repetição de alertas
- **Descrição:** Validar que o sistema não envia alertas duplicados
- **Modo de Falha:** F5

---

### TF6 — Teste de atualização do painel
- **Descrição:** Garantir que o status das doses seja atualizado corretamente em tempo real
- **Modo de Falha:** F6

---

### TF7 — Teste de integridade do histórico
- **Descrição:** Verificar se todas as confirmações são registradas corretamente
- **Modo de Falha:** F7

---

### TF8 — Teste de consistência de dados
- **Descrição:** Validar se os dados exibidos no histórico correspondem aos dados armazenados
- **Modo de Falha:** F8

---

### TF9 — Teste de controle de acesso
- **Descrição:** Verificar que usuários não autorizados não conseguem acessar dados
- **Modo de Falha:** F9

---

### TF10 — Teste de autorização
- **Descrição:** Garantir que usuários autorizados tenham acesso correto às funcionalidades
- **Modo de Falha:** F10

---

### TF11 — Teste de validação de entrada
- **Descrição:** Validar que horários inválidos não são aceitos no cadastro
- **Modo de Falha:** F11

---

### TF12 — Teste de persistência no cadastro
- **Descrição:** Garantir que dados cadastrados sejam corretamente armazenados
- **Modo de Falha:** F12

---

### TF13 — Teste de validade de convite
- **Descrição:** Validar funcionamento do link dentro do prazo de validade
- **Modo de Falha:** F13

---

### TF14 — Teste de duplicidade de convite
- **Descrição:** Garantir que convites duplicados não sejam criados
- **Modo de Falha:** F14

---

### TF15 — Teste de usabilidade
- **Descrição:** Avaliar se a interface é compreensível para o usuário final
- **Modo de Falha:** F15

---

## 3. Considerações

- Foram identificados 15 modos de falha, atendendo ao requisito mínimo do trabalho (5 por integrante).
- Cada modo de falha possui pelo menos uma ação de controle associada.
- A priorização foi realizada com base no RPN (Risk Priority Number).
- Os testes definidos permitem reduzir significativamente os riscos críticos do sistema.