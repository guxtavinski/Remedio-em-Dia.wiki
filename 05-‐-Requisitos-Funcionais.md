#### RF01 — Autenticação de usuário
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU01, HU03, RdN03
- **Descrição:** O sistema deve autenticar usuários por meio de e-mail e senha, validando as credenciais informadas e concedendo acesso ao painel principal quando válidas.
```gherkin
Funcionalidade: Login de usuário
 
  Cenário: Login com credenciais válidas
    Dado que o usuário possui cadastro na plataforma
    Quando ele informa e-mail e senha corretos
    Então o sistema deve autenticá-lo e redirecioná-lo ao painel principal
 
  Cenário: Login com senha incorreta
    Dado que o usuário possui cadastro na plataforma
    Quando ele informa a senha incorreta
    Então o sistema deve exibir a mensagem "E-mail ou senha inválidos"
```
 
---
 
#### RF02 — Cadastro do perfil do idoso
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU01, RdN01
- **Descrição:** O sistema deve registrar perfis de idosos contendo nome, data de nascimento e foto (opcional), associando o perfil ao usuário responsável.
```gherkin
Funcionalidade: Cadastro de idoso
 
  Cenário: Cadastro com dados obrigatórios preenchidos
    Dado que o usuário está autenticado como Familiar Responsável
    Quando ele preenche nome e data de nascimento do idoso e confirma o cadastro
    Então o sistema deve criar o perfil e exibi-lo no painel do responsável
```
 
---
 
#### RF03 — Cadastro de medicamentos
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU02, RdN04
- **Descrição:** O sistema deve registrar medicamentos associados a um idoso, incluindo nome, dose, via de administração, horários e período de uso.
```gherkin
Funcionalidade: Cadastro de medicamento
 
  Cenário: Cadastro com todos os campos obrigatórios
    Dado que o Familiar Responsável está na tela de medicamentos do idoso
    Quando ele preenche nome, dose, horário e data de início e confirma o cadastro
    Então o medicamento deve aparecer na lista de medicamentos ativos do idoso
 
  Cenário: Cadastro sem campo obrigatório
    Dado que o Familiar Responsável está na tela de medicamentos
    Quando ele tenta salvar sem informar o horário
    Então o sistema deve exibir "O horário de administração é obrigatório"
```
 
---
 
#### RF04 — Convite de cuidadores
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU03, RdN02, RdN03
- **Descrição:** O sistema deve gerar e enviar convites para vinculação de cuidadores ao perfil do idoso, utilizando o e-mail informado e registrando o status do convite.
```gherkin
Funcionalidade: Convite de cuidador
 
  Cenário: Convite enviado com sucesso
    Dado que o Familiar Responsável está na página de cuidadores
    Quando ele informa um e-mail válido e clica em "Convidar"
    Então o sistema deve enviar um e-mail de convite com link válido por 7 dias
    E exibir o cuidador com status "Convite pendente"
 
  Cenário: Convite para e-mail já vinculado
    Dado que o Familiar Responsável está na página de cuidadores
    Quando ele informa um e-mail que já está vinculado ao perfil do idoso
    Então o sistema deve exibir "Este cuidador já está vinculado ao perfil"
```
 
---
 
#### RF05 — Aceitação de convite por cuidador
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU04, RdN02, RdN03
- **Descrição:** O sistema deve processar a aceitação de convites de cuidadores por meio de link válido, criando conta quando necessário e vinculando o usuário ao perfil do idoso.
```gherkin
Funcionalidade: Aceitação de convite
 
  Cenário: Cuidador sem conta aceita convite
    Dado que o cuidador recebeu um e-mail de convite válido
    E ainda não possui conta na plataforma
    Quando ele clica no link do convite
    Então o sistema deve direcioná-lo ao formulário de cadastro
    E ao concluir o cadastro vinculá-lo automaticamente ao perfil do idoso
 
  Cenário: Cuidador com conta aceita convite
    Dado que o cuidador recebeu um e-mail de convite válido
    E já possui conta na plataforma
    Quando ele clica no link e faz login
    Então o sistema deve vinculá-lo ao perfil do idoso diretamente
    E exibir o perfil do idoso no seu painel
 
  Cenário: Link de convite expirado
    Dado que já passaram mais de 7 dias desde o envio do convite
    Quando o cuidador clica no link
    Então o sistema deve exibir "Este convite expirou. Peça ao responsável que envie um novo convite."
```
 
---
 
#### RF06 — Painel de doses do dia
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU06, RdN04, RdN06
- **Descrição:** O sistema deve apresentar a lista de doses agendadas para o dia, incluindo nome do medicamento, horário e status (pendente, confirmada ou atrasada), ordenadas por horário.
```gherkin
Funcionalidade: Painel de doses
 
  Cenário: Exibição das doses do dia
    Dado que existem medicamentos cadastrados para o idoso
    Quando o cuidador acessa o painel do dia
    Então o sistema deve listar cada dose com nome do medicamento, horário e status atual
    E as doses devem estar ordenadas por horário
```
 
---
 
#### RF07 — Confirmação de dose administrada
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU05, RdN05, RdN06
- **Descrição:** O sistema deve registrar a confirmação de administração de uma dose, associando o usuário responsável e o horário exato da confirmação, e atualizando o status da dose.
```gherkin
Funcionalidade: Confirmação de dose
 
  Cenário: Confirmação bem-sucedida
    Dado que existe uma dose pendente no painel do dia
    Quando o cuidador clica em "Confirmar administração"
    Então o sistema deve registrar nome do cuidador e horário
    E alterar o status da dose para "Confirmada"
 
  Cenário: Tentativa de confirmar dose já confirmada
    Dado que uma dose já foi confirmada
    Quando outro cuidador tenta confirmá-la novamente
    Então o sistema deve exibir "Esta dose já foi confirmada por [nome] às [horário]"
```
 
---
 
#### RF08 — Alerta de dose atrasada
 
- **Classificação:** Funcional
- **Prioridade:** Alta
- **Referências:** HU07, RdN07
- **Descrição:** O sistema deve gerar alertas para doses não confirmadas após o prazo definido, identificando medicamento, dose e horário previsto.
```gherkin
Funcionalidade: Alerta de dose atrasada
 
  Cenário: Dose não confirmada dentro do prazo
    Dado que uma dose estava agendada para um determinado horário
    E passaram-se 30 minutos sem nenhuma confirmação
    Quando o sistema verifica as doses pendentes
    Então todos os cuidadores vinculados devem receber um e-mail de alerta
    E o alerta deve identificar o medicamento, a dose e o horário previsto
    E o status da dose deve ser atualizado para "Atrasada"
 
  Cenário: Dose confirmada antes do prazo de alerta
    Dado que uma dose estava agendada para um determinado horário
    Quando ela é confirmada antes de 30 minutos após o horário
    Então nenhum alerta deve ser disparado
```
 
---
 
#### RF09 — Histórico de administrações
 
- **Classificação:** Funcional
- **Prioridade:** Média
- **Referências:** HU10, RdN08
- **Descrição:** O sistema deve armazenar e disponibilizar o histórico de administrações, incluindo medicamento, dose, usuário responsável e horário da confirmação, com suporte a filtros por período e medicamento.
```gherkin
Funcionalidade: Histórico de doses
 
  Cenário: Consulta do histórico
    Dado que doses foram confirmadas nos últimos dias
    Quando o Familiar Responsável acessa a tela de histórico
    Então o sistema deve exibir a lista de confirmações com data, hora, medicamento e nome do cuidador
    E ordenada da mais recente para a mais antiga
 
  Cenário: Filtro por medicamento
    Dado que o Familiar Responsável está na tela de histórico
    Quando ele seleciona um medicamento específico no filtro
    Então o sistema deve exibir apenas as confirmações referentes àquele medicamento
```
 
---
 
#### RF10 — Painel administrativo de usuários
 
- **Classificação:** Funcional
- **Prioridade:** Média
- **Referências:** HU11
- **Descrição:** O sistema deve disponibilizar funcionalidades de gerenciamento de usuários, permitindo busca, visualização e desativação de contas, mantendo os dados armazenados.
```gherkin
Funcionalidade: Gerenciamento de usuários
 
  Cenário: Desativação de usuário
    Dado que o Administrador está no painel de gerenciamento
    Quando ele busca um usuário pelo e-mail e clica em "Desativar conta"
    Então o sistema deve desativar o acesso desse usuário
    E exibir o status da conta como "Inativa"
```
 
---
 
#### RF11 — Visualização simplificada para o idoso
 
- **Classificação:** Funcional
- **Prioridade:** Média
- **Referências:** HU08
- **Descrição:** O sistema deve apresentar uma interface simplificada para visualização da rotina diária de medicamentos, exibindo nome, horário e status, sem disponibilizar ações de edição ou confirmação.
```gherkin
Funcionalidade: Visualização pelo idoso
 
  Cenário: Idoso acessa sua rotina do dia
    Dado que o idoso está autenticado na plataforma
    Quando ele acessa o painel principal
    Então o sistema deve exibir somente os medicamentos do dia com horário e status
    E não deve exibir botões de confirmação, edição ou gerenciamento
 
  Cenário: Tentativa de acesso a funções restritas
    Dado que o idoso está autenticado
    Quando ele tenta acessar a página de gerenciamento de medicamentos
    Então o sistema deve exibir "Você não tem permissão para acessar esta área"
```
 
---
 
#### RF12 — Edição e encerramento de medicamento
 
- **Classificação:** Funcional
- **Prioridade:** Média
- **Referências:** HU09, RdN08
- **Descrição:** O sistema deve atualizar os dados de medicamentos ativos e permitir seu encerramento, garantindo a preservação do histórico de administrações já registradas.
```gherkin
Funcionalidade: Edição de medicamento
 
  Cenário: Responsável edita a dose de um medicamento
    Dado que um medicamento está ativo no perfil do idoso
    Quando o Familiar Responsável altera a dose e salva
    Então o sistema deve aplicar a nova dose para as próximas administrações
    E preservar o histórico das doses registradas com a dose anterior
 
  Cenário: Responsável encerra um medicamento
    Dado que um medicamento está ativo no perfil do idoso
    Quando o Familiar Responsável clica em "Encerrar medicamento" e confirma
    Então o medicamento deve ser arquivado e não deve aparecer mais no painel do dia
    E seu histórico completo deve permanecer acessível na tela de histórico
```