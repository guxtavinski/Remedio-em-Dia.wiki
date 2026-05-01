### Personas
| Persona | Descrição |
|---------|-----------|
| **Familiar Responsável (FR)** | Familiar principal que cadastra o idoso e os medicamentos. |
| **Cuidador Familiar (CF)** | Familiar secundário convidado para acompanhar e confirmar doses. |
| **Idoso (ID)** | O próprio paciente, que pode consultar sua rotina de forma simplificada. |
| **Administrador do Serviço (AS)** | Gestor da plataforma, acessa o painel de gerenciamento. |
 
---
 
### HU01 — Cadastro do perfil do idoso
 
> Como **Familiar Responsável**, quero cadastrar um perfil para o meu familiar idoso, para que eu possa centralizar todas as informações de saúde dele na plataforma.
 
**Critérios de aceitação:**
- O sistema deve exigir nome e data de nascimento como campos obrigatórios.
- Após o cadastro, o perfil deve aparecer no painel do Familiar Responsável.
---
 
### HU02 — Cadastro de medicamentos
 
> Como **Familiar Responsável**, quero cadastrar os medicamentos do idoso com nome, dose, horários e período de uso, para que todos os cuidadores saibam o que deve ser administrado e quando.
 
**Critérios de aceitação:**
- O sistema deve exigir nome, dose, horário e data de início.
- O medicamento cadastrado deve aparecer imediatamente no painel de doses do dia se o horário for no dia corrente.
---
 
### HU03 — Convite de cuidadores
 
> Como **Familiar Responsável**, quero convidar outros familiares por e-mail para participar do cuidado, para que mais de uma pessoa possa acompanhar e confirmar as doses.
 
**Critérios de aceitação:**
- O sistema deve enviar um e-mail de convite com link de acesso válido por 7 dias.
- O cuidador convidado deve aparecer com status "Convite pendente" até aceitar.
---
 
### HU04 — Aceitação de convite
 
> Como **Cuidador Familiar**, quero aceitar um convite recebido por e-mail, para que eu possa me vincular ao perfil do idoso e participar do cuidado.
 
**Critérios de aceitação:**
- O link do convite deve ser válido por 7 dias.
- Se o cuidador ainda não tiver conta, o sistema deve direcioná-lo ao cadastro antes de concluir o vínculo.
- Se já tiver conta, o vínculo deve ser criado diretamente após o login.
---
 
### HU05 — Confirmação de dose administrada
 
> Como **Cuidador Familiar**, quero confirmar que administrei um medicamento ao idoso, para que os outros membros da família saibam que aquela dose foi dada.
 
**Critérios de aceitação:**
- Apenas uma confirmação deve ser aceita por janela de horário agendado.
- A confirmação deve registrar o nome do cuidador e o horário exato.
---
 
### HU06 — Visualização do painel de doses do dia
 
> Como **Cuidador Familiar**, quero ver uma lista das doses previstas para o dia com status (pendente/confirmada/atrasada), para que eu saiba rapidamente o que ainda precisa ser feito.
 
**Critérios de aceitação:**
- O painel deve exibir todas as doses do dia ordenadas por horário.
- O status de cada dose deve ser atualizado em tempo real sem precisar recarregar a página.
---
 
### HU07 — Alerta de dose não administrada
 
> Como **Cuidador Familiar**, quero receber um alerta quando uma dose está 30 minutos atrasada, para que eu possa agir rapidamente e evitar que o idoso fique sem o medicamento.
 
**Critérios de aceitação:**
- O alerta deve ser enviado por e-mail.
- O alerta deve identificar claramente o medicamento, a dose e o horário previsto.
---
 
### HU08 — Visualização simplificada da rotina pelo idoso
 
> Como **Idoso**, quero visualizar minha lista de medicamentos do dia de forma simples e clara, para que eu mesmo possa acompanhar minha rotina quando me sentir capaz.
 
**Critérios de aceitação:**
- A interface para o idoso deve usar fontes grandes e layout simplificado.
- Deve exibir apenas o nome do medicamento, o horário e se já foi administrado.
- O idoso não deve ter permissão para editar medicamentos ou confirmar doses.
---
 
### HU09 — Edição e encerramento de medicamento
 
> Como **Familiar Responsável**, quero editar ou encerrar um medicamento cadastrado, para que a lista reflita mudanças de prescrição sem perder o histórico anterior.
 
**Critérios de aceitação:**
- A edição deve preservar o histórico das doses registradas antes da mudança.
- O encerramento deve arquivar o medicamento sem deletar seu histórico.
---
 
### HU10 — Histórico de administrações
 
> Como **Familiar Responsável**, quero consultar o histórico de quem administrou cada dose e quando, para que eu tenha controle sobre o cumprimento da rotina medicamentosa.
 
**Critérios de aceitação:**
- O histórico deve exibir data, hora, medicamento e nome do cuidador.
- Deve ser possível filtrar por medicamento e por período de datas.
---
 
### HU11 — Gerenciamento de usuários pelo administrador
 
> Como **Administrador do Serviço**, quero visualizar e gerenciar os usuários cadastrados na plataforma, para garantir o bom funcionamento e suporte ao serviço.
 
**Critérios de aceitação:**
- O administrador deve conseguir buscar usuários por nome ou e-mail.
- O administrador deve conseguir desativar uma conta bloqueando o acesso sem deletar os dados.