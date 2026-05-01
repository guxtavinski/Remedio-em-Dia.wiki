| ID | Descrição | Prioridade | Referências |
|----|-----------|------------|-------------|
| **RNF01** | Toda comunicação entre front-end e back-end deve utilizar HTTPS e autenticação via token JWT. | Alta | RdN03 |
| **RNF02** | A interface do usuário deve ser responsiva e utilizável em dispositivos móveis sem scroll horizontal em viewports a partir de 360px. Botões de ação devem ter área de toque mínima de 44×44px (WCAG 2.1). | Alta | HU05, HU06 |
| **RNF03** | O sistema deve ter disponibilidade mínima de 99% nos horários entre 6h e 23h. | Média | RdN07 |
| **RNF04** | O sistema deve seguir as diretrizes WCAG 2.1 nível AA, com suporte a fontes ampliáveis, alto contraste e leitores de tela — especialmente na interface do idoso. | Alta | HU08 |
| **RNF05** | A confirmação de uma dose deve ser realizável em no máximo 3 toques/cliques a partir do painel do dia, sem necessidade de treinamento prévio. | Alta | HU04, HU05, HU06 |
| **RNF06** | O painel de doses do dia deve carregar em menos de 2 segundos em conexões móveis 4G. O alerta de dose atrasada deve ser disparado em no máximo 2 minutos após o gatilho de 30 minutos. | Alta | HU06, RdN07 |
| **RNF07** | O sistema de alertas deve garantir taxa mínima de entrega de 99% das notificações geradas. | Alta | RdN07, RF07 |
| **RNF08** | Os dados de saúde do idoso devem ser tratados conforme a LGPD, com consentimento explícito no cadastro e possibilidade de exclusão de conta e dados mediante solicitação do responsável. | Alta | RdN03 |
| **RNF09** | A API deve seguir o padrão REST e ser documentada, permitindo que novos front-ends ou integrações sejam adicionados sem reescrita do back-end. | Média | — |