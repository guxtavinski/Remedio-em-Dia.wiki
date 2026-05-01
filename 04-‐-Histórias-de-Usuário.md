### Personas

* **FR** — Familiar Responsável
* **CF** — Cuidador Familiar
* **ID** — Idoso
* **AS** — Administrador

### HU01 — Cadastro do perfil do idoso

**Como** FR
**Quero** cadastrar um perfil para o idoso
**Para** centralizar as informações

**Critérios de aceitação:**
* O sistema deve exigir nome e data de nascimento
* O perfil deve aparecer no painel do responsável

### HU02 — Cadastro de medicamentos

**Como** FR
**Quero** cadastrar medicamentos
**Para** orientar cuidadores

**Critérios de aceitação:**
* Deve exigir nome, dose, horário e data de início
* Deve aparecer no painel do dia

### HU03 — Convite de cuidadores

**Como** FR
**Quero** convidar cuidadores por e-mail

**Critérios:**
* Envio de convite com validade de 7 dias
* Status "Convite pendente"

### HU04 — Aceitação de convite

**Como** CF
**Quero** aceitar convite recebido

**Critérios:**
* Link válido por 7 dias
* Redirecionar para cadastro se não tiver conta
* Vincular automaticamente após login

### HU05 — Confirmação de dose

**Como** CF
**Quero** confirmar administração

**Critérios:**
* Apenas uma confirmação por dose
* Registrar usuário e horário

### HU06 — Painel do dia

**Como** CF
**Quero** visualizar doses do dia

**Critérios:**
* Lista ordenada por horário
* Atualização em tempo real

### HU07 — Alerta de dose atrasada

**Como** CF
**Quero** receber alertas de atraso

**Critérios:**
* Envio por e-mail
* Informações claras da dose

### HU08 — Visualização do idoso

**Como** ID
**Quero** visualizar minha rotina

**Critérios:**
* Interface simples
* Sem permissão de edição

### HU09 — Edição de medicamento

**Como** FR
**Quero** editar ou encerrar medicamentos

**Critérios:**
* Histórico deve ser preservado
* Encerramento arquiva o medicamento

### HU10 — Histórico de administrações

**Como** FR
**Quero** consultar histórico

**Critérios:**
* Exibir data, hora, medicamento e cuidador
* Permitir filtros

### HU11 — Gerenciamento de usuários

**Como** AS
**Quero** gerenciar usuários

**Critérios:**
* Buscar por nome ou e-mail
* Permitir desativação de contas