## 1. Organização

Os casos de teste foram modelados utilizando técnicas de teste de caixa preta:

* **Partição de Equivalência**
* **Tabela de Decisão**

Cada caso de teste está documentado em uma seção própria.

---

## 2. Casos de Teste

---

### CT01 — Partição de Equivalência (Login)

* **Tipo:** Aceite
* **Técnica:** Partição de Equivalência

**Descrição:** Validar autenticação de usuário através de e-mail e senha.

**Partições:**

* E-mail inválido
* E-mail válido não cadastrado
* E-mail válido cadastrado com senha correta
* E-mail válido cadastrado com senha incorreta

**Resultado Esperado:**

* E-mail inválido → erro de validação
* Credenciais incorretas → acesso negado
* Credenciais corretas → login realizado com sucesso

---

### CT02 — Tabela de Decisão (Cadastro de Medicamento)

* **Tipo:** Aceite
* **Técnica:** Tabela de Decisão

**Descrição:** Validar cadastro de medicamentos considerando o preenchimento dos campos obrigatórios.

**Condições:**

* Nome preenchido?
* Dose preenchida?
* Horário preenchido?
* Data de início preenchida?

**Ações:**

* Realizar cadastro
* Exibir mensagem de nome obrigatório
* Exibir mensagem de dose obrigatória
* Exibir mensagem de horário obrigatório
* Exibir mensagem de data de início obrigatória
* Exibir mensagem de campos obrigatórios não preenchidos

---

## 3. Considerações

* Foram utilizadas técnicas de Partição de Equivalência e Tabela de Decisão.
* Os testes cobrem cenários válidos e inválidos.
* Os cenários foram derivados dos requisitos funcionais RF01 (Autenticação de Usuário) e RF03 (Cadastro de Medicamentos).
* A modelagem possui rastreabilidade com os requisitos definidos para o sistema Remédio em Dia.
