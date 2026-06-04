# Versionamento
**SPRINT 5 _ DE 30 DE ABRIL À 28 DE MAIO DE 2026**

| DATA | VERSÃO | DESCRIÇÃO | AUTOR |
| :--- | :--- | :--- | :--- |
| 01/03/2026 |  [2.0](https://github.com/YeddaMC/Yedda_Projeto_Interdisciplinar_1_GTI_4/wiki/0-%E2%80%90-VERSIONAMENTO_SPRINT_0) | Revisão completa e atualização WIPEX. Reestruturação Ágil (Backlogs). Relação US x CU. Roadmap estratégico, Kanban e planejamento de Sprints. | Mary / Yedda |
| 15/03/2026 | [2.1](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/1_Vers%C3%A3o-2.1-%E2%80%90-trade-off-sprint-1-%E2%80%90-inclus%C3%A3o-da-APS1) | Atualização do escopo para inclusão da Modelagem NoSQL (APS1) e ajuste da SPRINT 1 - cronograma/esforço para rastreabilidade. | Mary / Yedda |
| 02/04/2026 | [2.2](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/2_Vers%C3%A3o-2.2) | Revisão Estratégica: Remodelagem do cronograma para refletir com fidelidade as entregas quinzenais e o calendário acadêmico. Por lógica de componentização de Header foram antecipados os componentes globais (Dark Mode e Favoritos) para a Sprint 1. Mitigação de riscos na fase de testes relacionados à instalação (APK) via "Build RN Web" sincronizado, garantindo engajamento e reaproveitamento total de código. | Mary / Yedda |
| 28/05/2026 | 2.3 | **Reajuste Estratégico e Trade-off de Escopo (Saúde/Cronograma):** Ajuste emergencial no Triângulo de Gestão (Escopo x Tempo x Custo). Devido à paralização imprevista do fluxo de desenvolvimento e entrega remota na Sprint 4, o ciclo de desenvolvimento da Sprint 5 foi estendido (acumulando o período de 30/04 a 28/05) para garantir a portabilidade do RN Web sem perda de qualidade técnica. Como *trade-off*, a Sprint 6 (Marketing e Métricas) foi suprimida e movida para "Desenvolvimento Futuro" no próximo semestre (Projeto III). O cronograma foi compactado para manter as fases críticas de Testes (Sprint 7) e Defesa/Apresentação (Sprint 8) dentro do calendário letivo. | Mary / Yedda |

---

## 5. ANÁLISE DE TRADE-OFF (GESTÃO DE CRISE)

Em decorrência de força maior (questões severas de saúde de integrante da equipe com reflexos nas Sprints 4 e 5), o projeto sofreu um desequilíbrio temporário em sua restrição tripla. Para mitigar riscos e salvar os critérios de aceitação do MVP, aplicamos  as seguintes manobras de governança:

1. **Abandono de Escopo Não-Crítico:** A antiga Sprint 6 (Marketing, Redes Sociais e Monitoramento de Métricas) foi removida do escopo atual do Projeto Interdisciplinar II absorvendo o impacto custo/tempo pelo ajuste de escopo. Essa Sprint provou ser o componente ideal para se deslocar por não possuir dependência técnica com o núcleo (core business) do software.
2. **Dilatação de Tempo (Sprint 5):** O período técnico que seria focado no marketing foi ocupado pela Sprint 5. Com isso, a portabilidade Web foi concluída mantendo a qualidade na persistência do banco de dados e Cloudinary via browser e mitigando os riscos relacionados a rejeição de instalação de apk e a falta de disponibilização para IOS.
3. **Antecipação Acadêmica:** As janelas de homologação e fechamento (Defesa/Apresentação) foram mantidas íntegras, realinhando o calendário interno aos prazos de encerramento da instituição de ensino.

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
| E9 - Qualidade | F11 - Testes | Execução de Testes: Validação de requisitos, segurança, filtros e fluxos do usuário. | Altíssima |
| E10 - Entrega | F12 - Final | Consolidação da documentação técnica final, elaboração do pacote de entrega e preparação da defesa do projeto. | Alta |
| E8 - Divulgação | F10 - Mkt | Landing Page, lançamento em redes sociais e monitoramento de métricas de engajamento. | Desenvolvimento Futuro (Projeto III) |
| E11 - Futuro | F13 - Monetiz. | Aplicação de regras de permissão de anúncios conforme o nível (plano) do usuário. | Desenvolvimento Futuro (Projeto III) |

---

## 3. Sequência Lógica de Desenvolvimento Atualizada
**(Fluxo de Escrita → Estruturação → Portabilidade → Teste)**

1. **Configuração de Ambiente e Conexão Firebase:** Setup inicial do projeto React Native e integração com o console do Firebase (Auth, Firestore e Storage).
2. **Criação da Base Visual (Componentização):** Desenvolvimento do Header e Navigation já com a implementação dos estados globais de Modo Claro/Escuro (RF21) e o esqueleto da lógica de Favoritos (CU08).
3. **Modelagem da Coleção "Users":** Estruturação do banco NoSQL para perfis de empreendedores e consumidores (APS1).
4. **Implementação do CU01 (Cadastrar) e CU02 (Login):** Criação das interfaces e lógica de persistência com criptografia de senha (Hash).
5. **Implementação do CU03 (Gerenciar Perfil):** Tela para edição de dados pessoais, foto e conformidade com LGPD (T5).
6. **Modelagem da Coleção "Ads" (Anúncios):** Estrutura no Firestore para receber os dados dos negócios, vinculando ID do usuário e campos de geolocalização.
7. **Integração de APIs de Apoio (Dados de Entrada):** Implementação do ViaCEP (autopreenchimento) e Nominatim (conversão de endereço em coordenadas Lat/Long).
8. **Implementação do CU07 (Cadastro de Negócio):** Formulário de anúncios (T6) com integração ao Cloudinary para upload e otimização de imagens (RF11/RF12).
9. **Criação de Massa de Dados (Seed):** Cadastro real de 5 a 10 anúncios para validar a persistência de coordenadas e imagens no banco.
10. **Implementação do CU04 (Motor de Busca - Core Business):** Desenvolvimento da lógica de busca hiperlocal por raio ajustável (500m a 8km), consumindo a latitude/longitude do banco.
11. **Implementação do CU05 e CU06 (Visualização e Conversão):** Tela de detalhes (T4) e acionamento do link externo para WhatsApp (RF07).
12. **Implementação do CU12 (Moderação Admin) e RF18 (Status):** Painel para o administrador aprovar anúncios e ajuste no motor de busca para exibir apenas itens "Aprovados".
13. **Implementação do CU11 (Denunciar):** Fluxo de reporte de conteúdo inadequado para análise do Admin.
14. **Portabilidade Web Estendida (Sprint 5):** Execução do "Build RN Web" com cronograma expandido para neutralizar o impacto de saúde da equipe, disponibilizando o sistema via navegador com reuso total da lógica e DB.
15. **Ciclo de Testes Globais (Sprint 7):** Execução de bateria de testes de caixa preta e integridade estrutural (CT01 a CT06) multiplataforma.
16. **Encerramento Técnico e Defesa (Sprint 8):** Elaboração da documentação final de entrega da etapa e preparação do material para defesa do projeto.

---

## 4. SPRINT BACKLOG (Histórico e Planejamento)

### SPRINT 0: Planejamento e Documentação
* **Período:** 19/Fev a 05/Março.
* **Foco:** Alinhamento estratégico e estruturação do projeto.
* **Entrega:** Documentação base versionada (V2.0) e planejamento das sprints concluído.

### SPRINT 1: Cadastro e Identidade
* **Período:** 05/Março a 19/Março.
* **Foco:** Setup de ambiente e sistema de usuários.
* **Entrega:** Ambiente funcional, Telas iniciais operacionais e APS1 (Modelo NoSQL) entregue em 19/03.

### SPRINT 2: Anúncios e Inteligência de Dados
* **Período:** 19/Março a 02/Abril.
* **Foco:** Preparação do inventário de serviços e geolocalização.
* **Entrega:** Base de dados com anúncios reais (Seed) e inteligência geográfica pronta.

### SPRINT 3: Motor de Busca Hiperlocal
* **Período:** 02/Abril a 16/Abril.
* **Foco:** Conectividade entre usuário e prestador.
* **Entrega:** Busca por localização funcional e integração com APIs de comunicação.

### SPRINT 4: Governança, Moderação e Adaptação Remota
* **Período:** 16/Abril a 30/Abril.
* **Foco:** Segurança do conteúdo e gestão administrativa em regime de contingência.
* **Nota Técnica:** Conduzida de forma remota devido a limitações de saúde de integrante.
* **Entrega:** Painel de controle administrativo e fluxo de moderação operacionais.

### SPRINT 5: Portabilidade React Native Web (Ciclo Expandido)
* **Período:** 30/Abril a 28/Mao. *(Duração estendida de 2 para 4 semanas, absorvendo o período da Sprint 6).*
* **Foco:** Mitigação total de riscos de instalação (barreira do APK) e da falta de disponibilização para IOS.
* **Tarefas:** Adaptação completa do ecossistema mobile para rodar em navegadores via React Native Web.
* **Entrega:** Aplicação publicada de forma funcional na Web e em total sincronia com Firestore/Cloudinary.

### SPRINT 6: Suprimida (Fusão Organizacional)
* **Período:** Absorvido pela extensão de tempo concedida à Sprint 5.
* **Justificativa:** Suprimida para realinhamento do Triângulo de Gestão sem comprometer o núcleo técnico do MVP. Suas features de Marketing migraram para o ecossistema de Projeto III aonde realmente serão necessárias ferramentas como analytics, conversão e mapas de calor.

### SPRINT 7: Validação e Testes de Aceite 
* **Período:** 28/Maio a 11/Junho.
* **Foco:** Usabilidade e estabilidade multiplataforma (Mobile e Web).
* **Tarefas:** Execução de Testes de Caixa Preta (CT01 a CT06) cobrindo autenticação, rotas, filtros e moderação.
* **Entrega:** Relatórios de conformidade e matriz de bugs mitigados.

### SPRINT 8: Consolidação, Defesa e Apresentação Final
* **Período:** 11/Junho a 25/Junho.
* **Foco:** Encerramento do ciclo de desenvolvimento e defesa acadêmica.
* **Tarefas:** Elaboração do pacote final de documentação técnica e estruturação da apresentação para a banca examinadora.
* **Entrega:** MVP refinado, documentação unificada e apresentação final concluída.

---

## 5. CRONOGRAMA DE SPRINTS RECALCULADO (V2.3)

| Sprint | Período | Atividade Prevista Descrição Técnica | Entrega (Milestone) | Estado |
| :--- | :--- | :--- | :--- | :--- |
| S0 | 19/02 a 05/03 | Planejamento, Documentação (V2.0) e Matrizes. | Planejamento, Documentação (V2.0) e Matrizes. | ✅ |
| S1 | 05/03 a 19/03 | Setup RN/Firebase, APS1 e Identidade Visual base. | Cadastro/Login com dados criptografados. UX Dark Mode. | ✅ |
| S2 | 19/03 a 02/04 | CRUD Ads, Integração Cloudinary, ViaCEP e Nominatim. | Inventário de anúncios com coordenadas geográficas. | ✅ |
| S3 | 02/04 a 16/04 | Lógica do motor de busca hiperlocal (raio 500m a 8km). | Core do sistema operacional (Busca e Conversão). | ✅ |
| S4 | 16/04 a 30/04 | Área Admin e Implantação de Regras de Segurança Baseadas em Papéis (RBAC). | Painel de controle administrativo operacional e validação de permissões de acesso (SuperAdmin, Admin, Moderador, Usuário) ativa. Regras de segurança de anúncios ativas. | ✅ |
| S5 | 30/04 a 28/05 | Build RN Web (Fusão com S6) e reuso da arquitetura. | Versão Web publicada e operacional. | ✅ |
| S7 | 28/05 a 11/06 | Execução de Testes de Caixa Preta (CT01-CT06). | Relatórios de Testes de Aceite multiplataforma concluídos. | PENDENTE |
| S8 | 11/06 a 25/06 | Documentação de encerramento da etapa e Defesa. | Apresentação oficial e MVP consolidado para entrega. | PENDENTE |

**DATA DA ENTREGA FINAL E DEFESA: 25/06.**

---

## Planejamento Mensal Atualizado:

### MÊS 1: FUNDAÇÃO E DADOS
**SPRINT 0 (19/02 a 05/03):** Planejamento, Documentação (V2.0) e Matrizes.  
**SPRINT 1 (05/03 a 19/03):** Setup RN/Firebase, APS1, Cadastro/Login e Componentes Globais.  

### MÊS 2: CORE BUSINESS E GEOLOCALIZAÇÃO
**SPRINT 2 (19/03 a 02/04):** CRUD de Anúncios, Fotos (Cloudinary) e Coordenadas.  
**SPRINT 3 (02/04 a 16/04):** Motor de busca por raio de proximidade (ViaCEP, Nominatim, GeoHash e Haversine).

### MÊS 3: MODERAÇÃO E PORTABILIDADE COMPACTA
**SPRINT 4 (16/04 a 30/04):** Painel de Moderação Admin e Gestão de Denúncias (Trabalho Remoto).  
**SPRINT 5 (30/04 a 28/05):** Execução e Ajustes do Build RN Web (Ciclo estendido pós-paralisação).  

### MÊS 4: HOMOLOGAÇÃO E ENCERRAMENTO INSTITUCIONAL
**SPRINT 7 (28/05 a 11/06):** [Bateria de Testes](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/issues/54)  
**SPRINT 8 (11/06 a 25/06):** Elaboração da Entrega Final do Desenvolvimento e Defesa do Projeto.  

**ENTREGA FINAL: 18/06 _ 25/06.**

---
### 🛠️ DESENVOLVIMENTO FUTURO (Fase de Monetização - Projeto III)
* **Sprint de Marketing e Métricas:** Antiga Sprint 6. Foi postergada estrategicamente para o próximo semestre, onde atuará como alavanca na extração de dados para cálculos iniciais como, por exemplo, o de custo de aquisição de usuários.