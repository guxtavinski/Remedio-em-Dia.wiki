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

