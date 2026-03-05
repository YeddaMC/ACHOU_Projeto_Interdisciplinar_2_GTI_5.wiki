### 6. MATRIZ DE RASTREABILIDADE INTEGRADA (RF → CU → TELAS)

| ID | Requisito Funcional (RF) | Caso de Uso (CU) | Tela(s) Correspondente(s) |
| :--- | :--- | :--- | :--- |
| **RF01** | Cadastro de perfil do empreendedor | CU01, CU03 | T2 (Cadastro), T5 (Perfil) |
| **RF02** | Captura de geolocalização do comércio | CU02 | T6 (Gerenciar Negócio) |
| **RF03** | Inclusão de WhatsApp validado | CU03, CU07 | T5 (Perfil), T6 (Anúncio) |
| **RF04** | Busca de serviços por proximidade | CU04 | T1 (Tela Inicial) |
| **RF05** | Listagem no raio de 15 minutos | CU04 | T1 (Tela Inicial) |
| **RF06** | Exibição de perfil com foto e distância | CU05 | T4 (Detalhes do Negócio) |
| **RF07** | Botão de destaque para WhatsApp | CU06 | T4 (Detalhes do Negócio) |
| **RF08** | Sistema de favoritos | CU08 | T1, T4, T9 (Favoritos) |
| **RF09** | Contratação de planos (4 níveis) | CU09 | T12 (Planos) |
| **RF10** | Badge 'Imperdível' (Premium) | CUExt | T1 (Lista), T4 (Detalhes) |
| **RF11** | Criação/Edição de anúncios por plano | CU07 | T6 (Formulário Anúncio) |
| **RF12** | Múltiplas fotos (1, 3 ou 5) | CU07 | T6 (Upload de Fotos) |
| **RF13** | Adição de links sociais (Nível 2+) | CU07 | T6 (Redes Sociais) |
| **RF14** | Painel de gestão do empreendedor | CU10 | T7 (Painel de Gestão) |
| **RF15** | Sincronização Firebase em tempo real | Global | Todas as Telas |
| **RF16** | Denúncia de conteúdo inadequado | CU11 | T4 (Detalhes), T10 (Contato) |
| **RF17** | Moderação de anúncios (Status) | CU12 | Painel Admin (Dashboard) |
| **RF18** | Filtro de anúncios aprovados | CU12 | T1 (Tela Inicial) |
| **RF20** | Modo claro e escuro (Temas) | CU03 | T5 (Configurações/Perfil) |

---

### 7. RASTREABILIDADE DE REQUISITOS NÃO FUNCIONAIS (RNF)

| ID | Requisito Não Funcional (RNF) | Caso de Uso Relacionado | Telas Impactadas |
| :--- | :--- | :--- | :--- |
| **RNF01** | Cadastro concluído em < 5 min / 3 passos | CU01, CU03 | T2 (Cadastro) |
| **RNF02** | Conexão WhatsApp em no máximo 3 cliques | CU06 | T4 (Detalhes) |
| **RNF03** | Portabilidade: Cross-platform (React Native) | Infraestrutura | T1 até T12 |
| **RNF06** | Tempo de carga inicial < 3 segundos | CU04 | T1 (Tela Inicial) |
| **RNF09** | Bloqueio de conta após 3 tentativas falhas | CU02 | T3 (Login) |