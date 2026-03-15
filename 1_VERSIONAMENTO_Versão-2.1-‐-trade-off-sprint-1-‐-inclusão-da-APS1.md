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

# 4. SPRINT BACKLOG (Ciclos de 2 Semanas)

### SPRINT 1: Infraestrutura e Identidade
* **Foco:** Setup, Cadastro de Usuários e Modelagem de Dados.
* **Tarefas:** Setup React Native + Firebase; **Elaboração da Modelagem NoSQL (APS1)**; Coleção "Users"; Implementar CU01, CU02 e CU03; **Versionamento 2.1 (Ajuste de Escopo/Trade-off)**.
* **Entrega:** Ambiente configurado, documentação técnica APS1 e sistema de perfis funcional.

### SPRINT 2: Preparação para o Core Business
* **Foco:** Dados do Negócio e Geolocalização.
* **Tarefas:** Coleção "Ads"; Implementar CU07; Integração GPS/Geocoding; Storage (Fotos); Seed de 10 anúncios.
* **Entrega:** Base de dados com inteligência geográfica e imagens.

### SPRINT 3: Entrega do Core Business
* **Foco:** O Coração do App.
* **Tarefas:** Implementar CU04 (Motor de Busca); CU05 (Detalhes); CU06 (WhatsApp).
* **Entrega:** Busca por proximidade funcional e conversão em contato.

### SPRINT 4: Engajamento e Gestão
* **Foco:** Retenção e Modelo de Negócio.
* **Tarefas:** Implementar CU08 (Favoritos); CU11 (Denúncia); CU10 (Painel Gestão); CU09 (Lógica Planos).
* **Entrega:** Ferramentas de controle para o anunciante e segurança.

### SPRINT 5: Governança e Refinamento
* **Foco:** Qualidade e Customização.
* **Tarefas:** Implementar CU12 (Admin); Refinar Filtros; Implementar Modo Claro/Escuro (RF21).
* **Entrega:** Sistema completo com governança administrativa e refinamentos de UI/UX.