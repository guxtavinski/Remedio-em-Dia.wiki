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