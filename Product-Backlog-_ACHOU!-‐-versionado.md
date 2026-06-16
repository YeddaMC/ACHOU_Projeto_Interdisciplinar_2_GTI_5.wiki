## 4. PRODUCT BACKLOG (V2.3)


### SPRINT 0: Planejamento e Documentação
* **Período:** 19/Fev a 05/Março.
* **Foco:** Alinhamento estratégico e estruturação do projeto.
* **Entrega:** Documentação base versionada (V2.0) e planejamento das sprints concluído.

### SPRINT 1: Cadastro e Identidade
* **Período:** 05/Março a 19/Março.
* **Foco:** Setup de ambiente e sistema de usuários. Tela inicial, cadastro e login.
* **Entrega:** Ambiente funcional, Telas iniciais operacionais e APS1 (Modelo NoSQL) entregue em 19/03.

### SPRINT 2: Anúncios e Inteligência de Dados
* **Período:** 19/Março a 02/Abril.
* **Foco:** Preparação do inventário de serviços e geolocalização.
* **Entrega:** Base de dados com anúncios publicados a partir da interface com registro dos dados de localização.

### SPRINT 3: Motor de Busca Hiperlocal
* **Período:** 02/Abril a 16/Abril.
* **Foco:** Conectividade entre usuário e prestador. Uso dos dados de localização para calculo de distancia.
* **Entrega:** Busca por localização funcional e integração com APIs de comunicação.

### SPRINT 4: Governança, Moderação e Adaptação Remota
* **Período:** 16/Abril a 30/Abril.
* **Foco:** Segurança do conteúdo e gestão administrativa.
* **Nota Técnica:** Conduzida de forma remota devido a limitações de saúde de integrante.
* **Entrega:** Painel de controle administrativo e fluxos de aprovação emoderação operacionais.

### SPRINT 5: Portabilidade React Native Web (Ciclo Expandido)
* **Período:** 30/Abril a 14/Maio e de 14/Maio a 28/Maio. ---  *(Janela temporal expandida, absorvendo o período da Sprint 6).*
* **Foco:** Mitigação total de riscos de instalação (barreira do APK) e da falta de disponibilização para IOS.
* **Tarefas:** Adaptação completa do ecossistema mobile para rodar em web via React Native Web.
* **Entrega:** Aplicação publicada de forma funcional na Web e total compartilhamento front-end e back-end.

### SPRINT 6: Suprimida (tríplice restrição)
* **Período:** Absorvido pela extensão de tempo concedida à Sprint 5 por paralisação temporária no desenvolvimento.
* **Justificativa:** Suprimida para realinhamento do Triângulo de Gestão sem comprometer a qualidade nem o núcleo técnico do MVP. Suas features mais voltadas para extração de dados e Marketing migraram para o ecossistema de Projeto III aonde realmente serão necessárias.

### SPRINT 7: Validação e Testes de Aceite 
* **Período:** 28/Maio a 11/Junho.
* **Foco:** Usabilidade e estabilidade multiplataforma (Mobile e Web).
* **Tarefas:** Execução de Testes de Caixa Preta cobrindo autenticação, rotas, filtros e moderação.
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
| S7 | 28/05 a 11/06 | Execução de Testes de Caixa Preta (CT01-CT06). | Relatórios de Testes de Aceite multiplataforma concluídos. | ✅ |
| S8 | 11/06 a 25/06 | Documentação de encerramento da etapa e Defesa. |  MVP consolidado para entrega. |  ✅ |

**DATA DA  DEFESA: 18/06.**  ✅
**DATA DA ENTREGA DO RELATÓRIO FINAL: 25/06.** EM ANDAMENTO

---

## Planejamento:

### MÊS 1: FUNDAÇÃO E DADOS
**SPRINT 0 (19/02 a 05/03):** Planejamento, Documentação (V2.0) e Matrizes.  
**SPRINT 1 (05/03 a 19/03):** Setup RN/Firebase, APS1, Cadastro/Login e Componentes Globais.  

### MÊS 2: CORE BUSINESS E GEOLOCALIZAÇÃO
**SPRINT 2 (19/03 a 02/04):** CRUD de Anúncios, Fotos (Cloudinary) e Coordenadas.  
**SPRINT 3 (02/04 a 16/04):** Motor de busca por raio de proximidade (ViaCEP, Nominatim, GeoHash e Haversine).

### MÊS 3: MODERAÇÃO E PORTABILIDADE COMPACTA
**SPRINT 4 (16/04 a 30/04):** Painel de Moderação Admin e Gestão de Denúncias (Trabalho Remoto).  
**SPRINT 5 (30/04 a 28/05):** Execução e Ajustes do Build RN Web (Ciclo estendido pós-paralisação).Sprint 6 remanejada.

### MÊS 4: HOMOLOGAÇÃO E ENCERRAMENTO INSTITUCIONAL
**SPRINT 7 (28/05 a 11/06):** [Bateria de Testes](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/issues/54)  
**SPRINT 8 (11/06 a 25/06):** Elaboração da Entrega Final do Desenvolvimento e Defesa do Projeto.  

