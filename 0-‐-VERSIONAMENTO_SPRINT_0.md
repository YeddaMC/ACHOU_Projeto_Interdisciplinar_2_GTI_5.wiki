# 1. VERSIONAMENTO

| Data | Versão | Descrição | Autor |
| :--- | :--- | :--- | :--- |
| 01/03/2026 | 2.0 | Revisão completa e atualização WIPEX. Reestruturação Ágil (Backlogs). Relação US x CU. Roadmap estratégico, Kanban e planejamento de Sprints. | Mary Ana / Yedda |

---

# 2. PROJECT BACKLOG (Visão Geral)

O **Project Backlog** consolida o escopo total do sistema **ACHOU!**, separando as entregas imediatas (MVP) das evoluções planejadas.

* **Objetivo:** Conectar usuários a serviços hiperlocais em um raio de 15 minutos.
* **Fases Atuais:** Infraestrutura, Cadastro de Anúncios com GPS e Motor de Busca.
* **Fases Futuras:** Sistema de Monetização (Níveis 1 a 4) e Interface Customizável (Dark Mode).

---

# 3. BACKLOG DO PRODUTO (Hierarquia)

| Épico | Feature | ID | História de Usuário (US) | Prioridade |
| :--- | :--- | :--- | :--- | :--- |
| **E1 - Acesso** | F1 - Autenticação | US01 | Cadastro para acessar e interagir. | Altíssima |
| | | US02 | Login para segurança e acesso aos dados. | Altíssima |
| | F2 - Gestão Perfil | US10 | Gerenciar perfil, editar info e foto. | Alta |
| **E2 - Localiz.** | F3 - Busca | US03 | Buscar serviços por proximidade (15 min). | Altíssima |
| | F4 - Geoloc. | US04 | Capturar localização para gerar coordenadas e aplicar filtros e calculos de distancia. | Alta |
| **E3 - Interação**| F5 - Comunicação | US05 | Visualizar detalhes, redes sociais, acessar rota e contatar pelo WhatsApp. | Alta |
| | F6 - Engajamento | US07 | Favoritar anúncios e armazenar favoritos para acesso rápido. | Média |
| **E4 - Seguran.**| F7 - Moderação | US08 | Publico só anúncio aprovado. Denunciar conteúdo impróprio. Gerenciar publicações e denúncias. | Média |
| **E5 - Futuro** | F8 - Monetização | US06 | Contratar planos para recursos extras. | Futuro |
| | F9 - Customiz. | US09 | Alternar entre modo claro e escuro. | Baixa |

---

# 4. SPRINT BACKLOG (Ciclos de 2 Semanas)

### SPRINT 1: Infraestrutura e Identidade
* **Foco:** Setup e Cadastro de Usuários.
* **Tarefas:** Setup React Native + Firebase; Coleção "Users"; 
* **Entrega:** Ambiente configurado e sistema de perfis funcional.

### SPRINT 2: Preparação para o Core Business
* **Foco:** Dados do Negócio e Geolocalização.
* **Tarefas:** Coleção "Ads"; Implementar CU07; Integração GPS/Geocoding; Storage (Fotos); Seed de 10 anúncios.
* **Entrega:** Base de dados com inteligência geográfica e imagens.

### SPRINT 3: Entrega do Core Business
* **Foco:** O Coração do App.
* **Tarefas:** Implementar georreferenciamento conectando usuários e comércio local.
* **Entrega:** Busca por proximidade funcional e conversão em contato.

### SPRINT 4: Engajamento e Gestão
* **Foco:** Retenção e Modelo de Negócio.
* **Tarefas:** Implementar  (Favoritos);  (Denúncia); CU10 (Painel Gestão); CU09 (Lógica Planos).
* **Entrega:** Ferramentas de controle para o anunciante e segurança.

### SPRINT 5: Governança e Refinamento
* **Foco:** Qualidade e Customização.
* **Tarefas:** Implementar CU12 (Admin); Refinar Filtros; Implementar Modo Claro/Escuro (RF21).
* **Entrega:**