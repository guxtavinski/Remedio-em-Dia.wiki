## 1. Índice de Atributos de Qualidade Relevantes
 
### 1.1 Atributos de Qualidade Selecionados
 
Para o sistema Remédio em Dia, foram definidos os seguintes atributos de qualidade com base na norma ISO/IEC 25010:
 
---
 
#### Funcionalidade (Adequação Funcional)
 
**Justificativa:** O sistema deve garantir que as funcionalidades de cadastro, visualização e confirmação de doses estejam corretas e completas, pois impactam diretamente a segurança do idoso.
 
**Metas:**
- 100% dos requisitos funcionais implementados devem possuir pelo menos 1 teste validado
- 0 falhas críticas em fluxos principais (cadastro, confirmação, alerta)
---
 
#### Confiabilidade
 
**Justificativa:** O sistema não pode falhar ao registrar ou exibir informações de administração de medicamentos.
 
**Metas:**
- Taxa de falha menor que 1% nas operações críticas
- Nenhuma perda de dados de confirmação de dose
---
 
#### Usabilidade
 
**Justificativa:** O sistema será utilizado por pessoas com diferentes níveis de familiaridade tecnológica, incluindo idosos.
 
**Metas:**
- Tempo médio para confirmar uma dose ≤ 5 segundos
- Fluxo de confirmação em no máximo 3 interações
- Taxa de erro do usuário < 5%
---
 
#### Desempenho
 
**Justificativa:** A resposta do sistema deve ser rápida para permitir uso em tempo real.
 
**Metas:**
- Tempo de resposta do painel ≤ 2 segundos
- Tempo de registro de confirmação ≤ 1 segundo
---
 
#### Segurança (Privacidade)
 
**Justificativa:** O sistema lida com dados sensíveis de saúde.
 
**Metas:**
- 100% das requisições protegidas por autenticação
- Nenhum acesso não autorizado a dados de outro idoso
---
 
#### Compatibilidade (Responsividade)
 
**Justificativa:** O sistema será acessado principalmente por dispositivos móveis.
 
**Metas:**
- Interface funcional em resoluções a partir de 360px
- 0 erros de layout que impeçam uso
---
 
## 2. Metodologia de Validação
 
### 2.1 Métricas Utilizadas
 
Para validar os atributos definidos, serão utilizadas as seguintes métricas:
 
| Métrica | Descrição |
|---------|-----------|
| **Cobertura de testes** | Percentual de requisitos funcionais cobertos por testes |
| **Taxa de falhas** | Número de falhas dividido pelo total de execuções |
| **Tempo de resposta** | Tempo médio entre requisição e resposta do sistema |
| **Tempo de interação do usuário** | Tempo necessário para completar tarefas críticas (ex.: confirmar dose) |
| **Taxa de erro do usuário** | Percentual de ações incorretas durante uso |
 
---
 
### 2.2 Ferramentas e Procedimentos
 
**Ferramentas:**
- Testes manuais baseados em Gherkin (derivados dos RFs)
- Postman para execução e validação de requisições à API
- Postman Collection Runner para medição de tempo de resposta dos endpoints
- Cronometragem manual para tempo de interação do usuário
- Logs do sistema para registro de falhas
**Procedimentos:**
 
1. Executar todos os cenários Gherkin definidos
2. Registrar resultados (sucesso/falha)
3. Medir tempo de execução das operações principais via Postman Collection Runner
4. Simular uso por diferentes perfis de usuário (Familiar Responsável, Cuidador, Idoso)
5. Validar controle de acesso enviando requisições sem token ou com token de perfil incorreto via Postman
6. Validar comportamento em dispositivos móveis
---
 
### 2.3 Métodos Não Viáveis no Contexto Acadêmico
 
Embora recomendados em ambiente profissional, os seguintes métodos não serão implementados neste projeto:
 
- Testes automatizados em larga escala (CI/CD)
- Testes de carga com múltiplos usuários simultâneos
- Monitoramento contínuo em produção
- Testes com usuários reais em larga escala
- Pentest conduzido por equipe especializada
- Auditoria de conformidade com a LGPD por consultoria jurídica
**Aplicação em cenário real:** Em um ambiente profissional, esses métodos seriam utilizados para:
 
- Validar desempenho sob carga real
- Garantir estabilidade contínua do sistema
- Coletar métricas reais de uso e erro
- Identificar vulnerabilidades de segurança antes do lançamento
- Assegurar conformidade legal com a proteção de dados dos usuários
---