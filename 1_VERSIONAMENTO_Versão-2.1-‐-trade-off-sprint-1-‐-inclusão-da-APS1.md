# 1. VERSIONAMENTO

| Data | Versão | Descrição | Autor |
| :--- | :--- | :--- | :--- |
| 01/03/2026 | [2.0](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/0-%E2%80%90-VERSIONAMENTO_SPRINT_0) | Revisão completa e atualização WIPEX. Reestruturação Ágil (Backlogs). Relação US x CU. Roadmap estratégico, Kanban e planejamento de Sprints. | Mary Ana / Yedda |
| 15/03/2026 | 2.1 | Atualização de escopo para inclusão da Modelagem NoSQL (APS1) e ajuste de cronograma/esforço devido ao trade-off técnico. | Mary Ana / Yedda |

---

# 2. PROJECT BACKLOG (Visão Geral)

O **Project Backlog** consolida o escopo total do sistema **ACHOU!**, separando as entregas imediatas (MVP) das evoluções planejadas.

* **Objetivo:** Conectar usuários a serviços hiperlocais em um raio de 15 minutos.
* **Fases Atuais:** Infraestrutura, Cadastro de Anúncios com GPS e Motor de Busca.
* **Fases Futuras:** Sistema de Monetização (Níveis 1 a 4) e Interface Customizável (Dark Mode).

---

# 3. BACKLOG DO PRODUTO (Hierarquia)

| Épico | Feature | ID | História de Usuário (US) / Atividade Técnica | Prioridade |
| :--- | :--- | :--- | :--- | :--- |
| **E0 - Governança** | **F0 - Modelagem** | **APS1** | **Modelagem Conceitual e Lógica NoSQL (Entrega 19/03/26).** | **Altíssima** |
| **E1 - Acesso** | F1 - Autenticação | US01 | Cadastro para acessar e interagir. | Altíssima |
| | | US02 | Login para segurança e acesso aos dados. | Altíssima |
| | F2 - Gestão Perfil | US10 | Gerenciar perfil, editar info e foto. | Alta |
| **E2 - Localiz.** | F3 - Busca | US03 | Buscar serviços por proximidade (15 min). | Altíssima |
| | F4 - Geoloc. | US04 | Indicar endereço para gerar coordenadas GPS. | Alta |
| **E3 - Interação** | F5 - Comunicação | US05 | Visualizar detalhes e clicar para WhatsApp. | Alta |
| | F6 - Engajamento | US07 | Favoritar anúncios para acesso rápido. | Média |
| **E4 - Seguran.** | F7 - Moderação | US08 | Gerenciar denúncias de conteúdo inadequado. | Média |
| **E5 - Futuro** | F8 - Monetização | US06 | Contratar planos para recursos extras. | Futuro |
| | F9 - Customiz. | US09 | Alternar entre modo claro e escuro. | Baixa |

---
## 4. SPRINT BACKLOG (ciclos de 2 semanas)

### SPRINT 1
**Foco:** T1, T2 e T3 com integração ao Firebase (cadastro e login).  
**Tarefas:** Configuração React Native + Firebase; coleção Usuários; implementação de T1 (Tela Inicial), T2 (Cadastro) e T3 (Login) com banco funcionando.  
**Entrega:** T1, T2 e T3 funcionais com Firebase.

### SPRINT 2
**Foco:** criação/edição de anúncios, gestão de perfil e gestão de anúncios.  
**Tarefas:** coleção Anúncios; implementação de T6 (Criação/Edição de Anúncio), T5 (Perfil de qualquer usuário, anunciante ou não), T7 (Painel de Gestão de anúncios); upload de imagens no Cloudinary.  
**Entrega:** T1, T5, T6 e T7 funcionais com anúncios e imagens.

### SPRINT 3
**Foco:** geolocalização e busca.  
**Tarefas:** GPS, ViaCEP e  Nominatim; busca por proximidade; detalhes e contato do negócio.  
**Entrega:** busca por localização funcional.

### SPRINT 4: Engajamento e Gestão
* **Foco:** Retenção, segurança e relacionamento com o usuário.
* **Tarefas:** Implementar T8 (Favoritos), T9 (Contato/Fale Conosco), T10 (Políticas) e T11 (Termos e Condições); consolidar fluxo de denúncia e comunicação.(admin)
* **Entrega:** Funcionalidades de engajamento, suporte ao usuário e conformidade (políticas e termos) ativas no app.



### SPRINT 5: Governança e Refinamento
* **Foco:** Administração e melhorias finais da experiência.
* **Tarefas:** Implementar T12 (Planos), módulo de administração, refino de filtros e ajustes finais de UI/UX.
* **Entrega:** Sistema final com governança administrativa, planos e refinamentos de uso.


