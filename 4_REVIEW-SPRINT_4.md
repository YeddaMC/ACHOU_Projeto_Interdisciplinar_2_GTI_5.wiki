# Análise de Revisão
**Projeto:** ACHOU! App  
**Sprint 4:** GOVERNANÇA E MODERAÇÃO  
**Período:** 16/04/2026 a 30/04/2026  
**Equipe:** YeddaMC & Mary-Ana-Carvalhais-Carneiro

---

## 1. 📅 Registro de Diários

| Data | Responsável | O que fiz? | O que farei hoje | Bloqueios |
| :--- | :--- | :--- | :--- | :--- |
| **17/04** | Equipe | Alinhamento técnico sobre consultas complexas NoSQL. | Criação de índices no Firestore. | Consultas complexas em banco não relacional. |
| **22/04** | Equipe | **Reunião de Realinhamento:** Sessão estendida para ajuste de cronograma pós-pausa forçada. | Intensificar horas focadas para recuperação do tempo. | Pausa forçada no cronograma. |
| **05/05** | YeddaMC | Implementação de lógica RBAC e Claims de Administrador. | Testes de fluxo de aprovação de anúncios. | Não. |
| **08/05** | Mary Ana | UI do Painel Administrativo e telas de listagem de denúncias. | Integração com o backend de moderação. | Não. |
| **12/05** | Equipe | Finalização dos testes e revisão dos fluxos de governança e moderação. | Preparar relatório de fechamento. | Não. |

---

## 2. 📋 Itens da Iteração (Backlog da Sprint 4)
*Foco: Implementar ferramentas de governança, moderação de conteúdo e gestão de denúncias.*

### #27 - FLUXO DE MODERAÇÃO - Criar ação administrativa para aprovar/reprovar anúncio.
* **Status:** ✅ Concluída

### #28 - FLUXO DE MODERAÇAO - Salvar motivo da reprovação e data/hora da decisão.
* **Status:** ✅ Concluída

### #29 - Moderação de Denúncias - Criar fila de denúncias para análise.
* **Status:** ✅ Concluída

### #30 - DENÚNCIA - Criar status de denúncia: aberta, em análise, resolvida.
* **Status:** ✅ Concluída

### #32 - DENÚNCIA - Registro histórico da ação tomada na denúncia.
* **Status:** ✅ Concluída

### #35 - Painel Administrativo - Criar tela de login administrativo com verificação de papel.
* **Status:** ✅ Concluída

### #36 - PAINEL ADMIN - Criar dashboard com contadores: pendentes, aprovados, solicitações.
* **Status:** ✅ Concluída

### #37 - PAINEL ADMIN - Criar tela de moderação de anúncios pendentes.
* **Status:** ✅ Concluída

### #38 - PAINEL ADMIN - Criar tela de análise de denúncias.
* **Status:** ✅ Concluída

### #39 - PAINEL ADMIN - Criar tela de gestão de permissões.
* **Status:** ✅ Concluída

### #41 - CRITÉRIOS DE ACEITE - Testes e Ajustes finais da Sprint.
* **Status:** ✅ Concluída

### #42 - REVIEW_SPRINT4 - Relatório de Fechamento da Sprint.
* **Status:** ✅ Concluída

---

## 3. 📝 Relatório de Revisão e Retrospectiva

### 3.1 Planejado vs. Realizado
* **Total de Tarefas Planejadas:** 12
* **Total de Tarefas Concluídas:** 12
* **Status:** 100% de conclusão do escopo prioritário da Sprint 4.

**Ajustes de Escopo:**
* `EtapaFutura_CódigosPromocionais`: Testar concessão de anúncio extra desbloqueando nova publicação.
* `EtapaFutura_tokens(claims)`: Validar logs de auditoria detalhados em todas as ações administrativas.
* *Justificativa:* Estes itens serão mais relevantes em fases futuras (monetização) e não afetam as funcionalidades essenciais do MVP. A decisão visa otimizar o tempo de entrega.

### 3.2 Síntese de Decisões Técnicas
* **Atribuição de Papéis via RBAC:** Implementação de controle de acesso baseado em funções (Role-Based Access Control) para segurança do painel administrativo.
* **Otimização de Consultas NoSQL:** Resolução dos retornos dinâmicos através da criação de índices para consultas complexas relacionadas à moderação de denúncias e aprovação de anúncios.

### 3.3 Análise Crítica: Dificuldades e Aprendizados
* **Dificuldades Encontradas:**
    * **Consultas Complexas em NoSQL:** O desafio de estruturar dados não relacionais para filtros dinâmicos de governança.
    * **Gestão de Tempo e Imprevistos:** Adaptação do fluxo de trabalho após uma pausa forçada que exigiu resiliência e foco extra para cumprir o cronograma das sprints.
* **Aprendizados:**
    * **Flexibilidade Ágil:** A importância de substituir cerimônias curtas (Dailys) por reuniões de realinhamento profundo quando o cenário externo muda.
    * **Recuperação de Cronograma:** Uso de horas focadas para mitigar atrasos e garantir a entrega final prevista para maio.