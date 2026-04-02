# Versionamento
**SPRINT 2 _ DE 19 DE MARÇO À 02 DE ABRIL DE 2026**

| DATA | VERSÃO | DESCRIÇÃO | AUTOR |
| :--- | :--- | :--- | :--- |
| 01/03/2026 |  [2.0](https://github.com/YeddaMC/Yedda_Projeto_Interdisciplinar_1_GTI_4/wiki/0-%E2%80%90-VERSIONAMENTO_SPRINT_0) | Revisão completa e atualização WIPEX. Reestruturação Ágil (Backlogs). Relação US x CU. Roadmap estratégico, Kanban e planejamento de Sprints. | Mary / Yedda |
| 15/03/2026 | [2.1](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/1_Vers%C3%A3o-2.1-%E2%80%90-trade-off-sprint-1-%E2%80%90-inclus%C3%A3o-da-APS1) | Atualização do escopo para inclusão da Modelagem NoSQL (APS1) e ajuste da SPRINT 1 - cronograma/esforço para rastreabilidade. | Mary / Yedda |
| 02/04/2026 | 2.2 | Revisão Estratégica: Remodelagem do cronograma para refletir com fidelidade as entregas quinzenais e o calendário acadêmico. Por lógica de componentização de Header foram antecipados os componentes globais (Dark Mode e Favoritos) para a Sprint 1. Mitigação de riscos na fase de testes relacionados à instalação (APK) via "Build RN Web" sincronizado, garantindo engajamento e reaproveitamento total de código. | Mary / Yedda |

---

## 1. MATRIZ DE RASTREABILIDADE

| ID | Requisito Funcional (RF) | Caso de Uso (CU) | Tela(s) Correspondente(s) |
| :--- | :--- | :--- | :--- |
| RF01 | Cadastro de conta e perfil | CU01 (Cadastrar) | T2 (Cadastro), T5 (Perfil) |
| RF02 | Login com criptografia de senha | CU02 (Logar) | T3 (Login) |
| RF03 | Modo Claro/Escuro e Favoritos (Componentes) | CU03 (Configurar UI) | Header / T5 |
| RF04 | Busca por proximidade (Raio 500m a 8km) | CU04 (Buscar) | T1 (Tela Inicial) |
| RF05 | Motor de busca (Consumo de dados Lat/Long) | CU04 (Buscar) | T1 (Tela Inicial) |
| RF06 | Exibição de detalhes, foto e distância | CU05 (Visualizar) | T4 (Detalhes) |
| RF07 | Botão/Link direto para WhatsApp | CU06 (Contactar) | T4 (Detalhes) |
| RF10 | Criação de anúncio e preenchimento via CEP | CU07 (Anunciar) | T6 (Criar Anúncio) |
| RF11 | Upload e otimização de imagens (Cloudinary) | CU07 (Anunciar) | T6 (Criar Anúncio) |
| RF12 | Persistência de dados do anúncio no Firebase | CU07 (Anunciar) | T6 (Criar Anúncio) |
| RF08 | Gestão de favoritos (Salvar/Remover) | CU08 (Favoritar) | T1, T4, T9 |
| RF14 | Painel de controle do empreendedor | CU10 (Gerir Conta) | T7 (Painel Gestão) |
| RF16 | Envio de denúncia de conteúdo | CU11 (Denunciar) | T4 (Detalhes) |
| RF17 | Moderação e Aprovação de anúncios | CU12 (Moderar) | Painel Admin |
| RF18 | Filtro de status "Aprovado" na busca | CU12 (Moderar) | T1 (Tela Inicial) |
| RF14 | Portabilidade Web (Acesso via navegador) | CU13 (Acessar Web) | Browser |

| ID | Requisito Não Funcional (RNF) | Caso de Uso Relacionado | Impacto / Tela |
| :--- | :--- | :--- | :--- |
| RNF01 | Cadastro concluído em < 5 min / 3 passos | CU01 | T2 (Fluxo de Cadastro) |
| RNF02 | Conexão WhatsApp em no máximo 3 cliques | CU06 | T1 → T4 → WhatsApp |
| RNF03 | Cross-platform (RN + Build Web) | CU13 | Mobile e Browser |
| RNF04 | Carregamento do motor de busca < 3 seg | CU04 | T1 (Busca) |
| RNF05 | Segurança: Criptografia de dados (Hash) | CU02 | Servidor / Banco |
| RNF06 | Conformidade LGPD (Termos de Uso) | CU01 | T2 (Cadastro) |

---

## 2. PROJECT BACKLOG (Revisado)

| Épico | Feature | História de Usuário (US) / Atividade Técnica | Prioridade |
| :--- | :--- | :--- | :--- |
| E0 - Governança | Planejamento | Revisão de documentos anteriores. Sprint planning - histórias de usuário, itens do backlog priorizado, estimativas de tempo, planejamento das sprints. | Altíssima |
| E1 - Governança | F0 - Modelagem | Modelagem Conceitual e Lógica NoSQL (Entrega 19/03/26). | Altíssima |
| E2 - Acesso | F1 - Autenticação | Configuração de ambiente de desenvolvimento. React native e firebase. Criação de componentes. (header já com estados globais favoritos(sprint3) e dark model(sprint4)). | Altíssima |
| | F1 - Autenticação | Cadastro para criação de conta que permite interagir com a plataforma. | Altíssima |
| | | Login para segurança e acesso aos dados do usuário. Criptografia de senhas de acesso. | Altíssima |
| | F2 - Gestão Perfil | Gerenciar perfil. Conformidade legal com a LGPD. | Alta |
| E3 - Anúncios | F3 - Gestão Ads | Criar e editar anúncios (T4). Formulários de criação e edição com integração de mídia. | Altíssima |
| | F3.1 - Mídia | Integração com Cloudinary para otimização, upload e vinculação da URL da imagem no Firebase. | Alta |
| E4 - Localiz. | F4 - Geoloc. | Indicar endereço/CEP para auto preenchimento do cadastro(ViaCEP) e geração coordenadas via Nominatim. | Alta |
| | F4.1 - Dados DB | Tratamento e estruturação dos dados disponíveis no banco (Lat/Long) para servir de base ao motor de busca. | Altíssima |
| | F5 - Busca | Motor de busca: Buscar serviços por proximidade (Raio de 500m a 8km). Alterado de tempo para distância após reunião com o Product Owner. | Altíssima |
| E5 - Interação | F6 - Comunicação | Visualizar detalhes do anúncio e clicar para abrir WhatsApp. | Alta |
| | F7 - Engajamento | Favoritar anúncios para acesso rápido (Implementado na criação do componente header na Sprint 1). | Média |
| E6 - Seguran. | F8 - Moderação | Painel de Admin para gerenciar denúncias. | Média |
| E7 - Portabilidade | F9 - Web | "Build RN Web": Configuração de build e ajustes de estilo para execução em navegador. Reaproveitamento total de código e backend (Mitigação de risco). | Alta |
| E8 - Divulgação | F10 - Mkt | Landing Page, lançamento em redes sociais e monitoramento de métricas de engajamento. | Média |
| E9 - Qualidade | F11 - Testes | Execução de Testes: Validação de requisitos, segurança, filtros e fluxos do usuário. | Altíssima |
| E10 - Entrega | F12 - Final | Consolidação da documentação técnica final e ajustes de iteração. | Alta |
| E11 - Futuro | F13 - Monetiz. | Aplicação de regras de permissão de anúncios conforme o nível (plano) do usuário (Na fase de testes representa uma barreira de acesso). | Futuro |

---

## 3. Sequência Lógica de Desenvolvimento Atualizada
**(Fluxo de Escrita → Estruturação → Portabilidade → Teste)**

1.  **Configuração de Ambiente e Conexão Firebase:** Setup inicial do projeto React Native e integração com o console do Firebase (Auth, Firestore e Storage).
2.  **Criação da Base Visual (Componentização):** Desenvolvimento do Header e Navigation já com a implementação dos estados globais de Modo Claro/Escuro (RF21) e o esqueleto da lógica de Favoritos (CU08).
3.  **Modelagem da Coleção "Users":** Estruturação do banco NoSQL para perfis de empreendedores e consumidores (APS1).
4.  **Implementação do CU01 (Cadastrar) e CU02 (Login):** Criação das interfaces e lógica de persistência com criptografia de senha (Hash).
5.  **Implementação do CU03 (Gerenciar Perfil):** Tela para edição de dados pessoais, foto e conformidade com LGPD (T5).
6.  **Modelagem da Coleção "Ads" (Anúncios):** Estrutura no Firestore para receber os dados dos negócios, vinculando ID do usuário e campos de geolocalização.
7.  **Integração de APIs de Apoio (Dados de Entrada):** Implementação do ViaCEP (autopreenchimento) e Nominatim (conversão de endereço em coordenadas Lat/Long).
8.  **Implementação do CU07 (Cadastro de Negócio):** Formulário de anúncios (T6) com integração ao Cloudinary para upload e otimização de imagens (RF11/RF12).
9.  **Criação de Massa de Dados (Seed):** Cadastro real de 5 a 10 anúncios para validar a persistência de coordenadas e imagens no banco.
10. **Implementação do CU04 (Motor de Busca - Core Business):** Desenvolvimento da lógica de busca hiperlocal por raio ajustável (500m a 8km), consumindo a latitude/longitude do banco.
11. **Implementação do CU05 e CU06 (Visualização e Conversão):** Tela de detalhes (T4) e acionamento do link externo para WhatsApp (RF07).
12. **Implementação do CU12 (Moderação Admin) e RF18 (Status):** Painel para o administrador aprovar anúncios e ajuste no motor de busca para exibir apenas itens "Aprovados".
13. **Implementação do CU11 (Denunciar):** Fluxo de reporte de conteúdo inadequado para análise do Admin.
14. **Portabilidade Web (Mitigação de Risco):** Execução do "Build RN Web" (Sprints 5 e 6) para disponibilizar o sistema via navegador, garantindo o reuso total da lógica e backend.
15. **Landing Page e Marketing:** Criação da página de entrada web e início do monitoramento de métricas de engajamento.
16. **Ciclo de Testes de Caixa Preta (UAT):** Execução da bateria de testes CT01 a CT06 para validar a integridade de todas as funcionalidades antes da entrega final.

---

## 4. SPRINT BACKLOG (Ciclos de 2 Semanas)

### SPRINT 0: Planejamento e Documentação
* **Período:** 19/Fev a 05/Março.
* **Foco:** Alinhamento estratégico e estruturação do projeto.
* **Tarefas:** Revisão de documentos do PI1 e feedbacks WIPEX; Elaboração da Relação de US, Mapeamento de Tarefas, Matrizes de Risco e Rastreabilidade; Configuração do Kanban e Tabela Geral.
* **Entrega:** Documentação base versionada (V2.0) e planejamento das sprints concluído.

### SPRINT 1: Cadastro e Identidade
* **Período:** 05/Março a 19/Março.
* **Foco:** Setup de ambiente e sistema de usuários.
* **Tarefas:** Configuração React Native + Firebase; Estruturação da Coleção "Users"; Implementação de Cadastro, Login e Gestão de Perfil (LGPD).
* **Antecipação Técnica:** Criação dos componentes Header e Footer já integrando a lógica de Favoritos e Dark Mode.
* **Entrega:** Ambiente funcional, Telas iniciais operacionais e APS1 (Modelo NoSQL) entregue em 19/03.

### SPRINT 2: Anúncios e Inteligência de Dados
* **Período:** 19/Março a 02/Abril.
* **Foco:** Preparação do inventário de serviços e geolocalização.
* **Tarefas:** Criação da Coleção "Ads" e Componente Cards (T4); Formulários de Criação/Edição; Integração com Cloudinary (upload/otimização de imagens).
* **Geolocalização:** Integração ViaCEP e Nominatim para conversão de endereço em coordenadas; Vinculação de Lat/Long no Firebase para o motor de busca.
* **Entrega:** Base de dados com anúncios reais (Seed) e inteligência geográfica pronta.

### SPRINT 3: Motor de Busca Hiperlocal
* **Período:** 02/Abril a 16/Abril.
* **Foco:** Conectividade entre usuário e prestador.
* **Tarefas:** Implementação do Motor de Busca com filtros de proximidade; Aplicação de raio ajustável (500m a 8km).
* **Interação:** Ativação de links externos (WhatsApp e Maps) para conversão direta.
* **Entrega:** Busca por localização funcional e integração com APIs de comunicação.

### SPRINT 4: Governança e Moderação
* **Período:** 16/Abril a 30/Abril.
* **Foco:** Segurança do conteúdo e gestão administrativa.
* **Tarefas:** Criação da Tela de Admin para aprovação/rejeição de anúncios; Sistema de análise de denúncias; Planejamento de regras para planos de negócio futuros.
* **Entrega:** Painel de controle administrativo e fluxo de moderação operacionais.

### SPRINT 5: Portabilidade React Native Web
* **Período:** 30/Abril a 14/Maio.
* **Foco:** Mitigação de riscos de instalação (barreira do APK).
* **Tarefas:** Adaptação do projeto para React Native Web; Reaproveitamento total da estrutura existente (Firebase e Cloudinary) para acesso via navegador.
* **Entrega:** Version sincronizada acessível via Web para facilitar engajamento e testes iniciais.

### SPRINT 6: Marketing e Métricas
* **Período:** 14/Maio a 28/Maio.
* **Foco:** Divulgação e análise de comportamento.
* **Tarefas:** Lançamento em Redes Sociais; Monitoramento de métricas de engajamento e retenção de usuários.
* **Entrega:** Estratégia de marketing executada e relatórios de métricas iniciais.

### SPRINT 7: Validação e Testes de Aceite (UAT)
* **Período:** 28/Maio a 11/Junho.
* **Foco:** Garantia de qualidade e usabilidade.
* **Tarefas:** Execução de Testes de Caixa Preta (CT01 a CT06) abrangendo Login, Cadastro, WhatsApp, Filtros GPS, Favoritos e Segurança.
* **Entrega:** Relatório de bugs e validação de conformidade com os Critérios de Aceite (CA01-CA04).

### SPRINT 8: Ajustes Finais
* **Período:** 11/Junho a 25/Junho.
* **Foco:** Estabilização e documentação final.
* **Tarefas:** Correção de problemas identificados na Sprint 7; Consolidação da documentação.
* **Entrega:** MVP finalizado e pronto para a apresentação oficial em 02/Julho.

---

## 4. CRONOGRAMA DE SPRINTS: PROJETO ACHOU! V2.0 (8 CICLOS)

| Sprint | Período | Atividade Prevista Descrição Técnica | Entrega (Milestone) | Estado |
| :--- | :--- | :--- | :--- | :--- |
| S0 | 19/02 a 05/03 | Planejamento, Documentação (V2.0) e Matrizes. | Planejamento, Documentação (V2.0) e Matrizes. | ✅ |
| S1 | 05/03 a 19/03 | Setup RN/Firebase, APS1, Cadastro/Login e Componentização (Header/Dark Mode/Favoritos). | Ambiente configurado (back end) e Identidade Visual base (front end). Cadastro e Login com dados persistentes e criptografia de senha. Gestão de perfil com crud e conformidade com a LGPD. UX - dark mode. Engajamento - favoritos. | ✅ |
| S2 | 19/03 a 02/04 | CRUD de Anúncios, Integração Cloudinary (Fotos), ViaCEP e Nominatim (Coordenadas). | Inventário de anúncios com inteligência geográfica. | ✅ |
| S3 | 02/04 a 16/04 | Motor de busca e conexão entre usuários e anunciantes. | O "Coração" do App funcional (Busca e Conversão). | EM ANDAMENTO |
| S4 | 16/04 a 30/04 | Painel de Moderação Admin (Aprovações/Denúncias) e Lógica de Planos. | Ferramentas de segurança e regras de negócio. Interface administrativa para controle de status dos anúncios. | PENDENTE |
| S5 | 30/04 a 14/05 | Build RN Web (Parte 1). Configuração de build para navegador e reuso de lógica/DB. | Versão Web funcional (Mitigação de risco do APK). Sincronização total com o banco de dados via browser. | PENDENTE |
| S6 | 14/05 a 28/05 | Build RN Web (Parte 2), Landing Page e Início do Marketing/Métricas. | Plataforma publicada na web, Landing Page operacional para captação e métricas de engajamento iniciais. | PENDENTE |
| S7 | 28/05 a 11/06 | Execução de Testes de Caixa Preta (CT01-CT06) e validação de segurança. | Relatórios de Testes de Aceite concluídos. Validação de fluxos críticos (Cadastro, Busca e WhatsApp). | PENDENTE |
| S8 | 11/06 a 25/06 | Ajustes finais pós-testes e Consolidação da Documentação. | MVP refinado e documentação técnica finalizada para entrega. | PENDENTE |

**ENTREGA FINAL: 02/07.**

---

## Planejamento mensal :

### MÊS 1: FUNDAÇÃO E DADOS
**SPRINT 0 (19/02 a 05/03):** Planejamento, Documentação (V2.0) e Matrizes.  
**SPRINT 1 (05/03 a 19/03):** Setup RN/Firebase, APS1, Cadastro/Login e Componentização (Header/Dark Mode/Favoritos).  
**Entrega:** Ambiente configurado (back end) e Identidade Visual base(front end). Cadastro e Login com dados persistentes e criptografia de senha. Gestão de perfil com crud e conformidade com a LGPD. UX - darl model. Engajamento - favoritos

### MÊS 2: CORE BUSINESS E GEOLOCALIZAÇÃO
**SPRINT 2 (19/03 a 02/04):** CRUD de Anúncios, Integração Cloudinary (Fotos), ViaCEP e Nominatim (Coordenadas).  
**Entrega:** Inventário de anúncios com inteligência geográfica.  
**SPRINT 3 (02/04 a 16/04):** Motor de busca e conexão entre usuários e anunciantes.  
**Entrega:** O "Coração" do App funcional (Busca e Conversão).

### MÊS 3: GOVERNANÇA E PORTABILIDADE WEB
**SPRINT 4 (16/04 a 30/04):** Painel de Moderação Admin (Aprovações/Denúncias) e Lógica de Planos.  
**Entrega:** Ferramentas de segurança e regras de negócio.  
**SPRINT 5 (30/04 a 14/05):** Build RN Web (Parte 1). Configuração de build para navegador e reuso de lógica/DB.  
**Entrega:** Versão Web funcional (Mitigação de risco do APK).

### MÊS 4: LANÇAMENTO E QUALIDADE
**SPRINT 6 (14/05 a 28/05):** Build RN Web (Parte 2), Landing Page e Início do Marketing/Métricas.  
**SPRINT 7 (28/05 a 11/06):** Execução de Testes de Caixa Preta (CT01-CT06) e validação de segurança.  
**SPRINT 8 (11/06 a 25/06):** Ajustes finais pós-testes e Consolidação da Documentação.  

**ENTREGA FINAL: 02/07.**