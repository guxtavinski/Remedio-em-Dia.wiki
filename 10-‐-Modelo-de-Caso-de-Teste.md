## 1. Objetivo

Este documento define o padrão para criação de casos de teste no sistema **Remédio em Dia**, garantindo consistência, rastreabilidade e cobertura adequada dos requisitos e modos de falha.

---

## 2. Estrutura do Caso de Teste

Cada caso de teste deve seguir o seguinte template:

- **ID:** Identificador único (ex: T1, TF1, TC01)
- **Tipo:** Teste de Aceite ou Teste de Controle de Falha
- **Técnica:** Partição de Equivalência, Análise de Valor de Borda ou Tabela de Decisão
- **Descrição:** Resumo do objetivo do teste
- **Pré-condições:** Estado necessário do sistema antes da execução
- **Entradas:** Dados utilizados no teste
- **Passos:** Sequência de ações realizadas
- **Resultado Esperado:** Comportamento esperado do sistema

---

## 3. Diretrizes

- Cada teste deve cobrir pelo menos um requisito ou modo de falha.
- Deve-se evitar redundância entre testes.
- Os testes devem ser independentes entre si.
- Sempre que possível, utilizar dados representativos de cenários reais.

---