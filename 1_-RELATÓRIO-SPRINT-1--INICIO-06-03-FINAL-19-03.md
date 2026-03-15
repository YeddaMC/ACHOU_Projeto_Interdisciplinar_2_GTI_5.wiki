# Documento de Gestão e Monitoramento do Projeto Interdisciplinar II - GTI
**SPRINT 1** **INÍCIO:** 06 DE MARÇO DE 2026  
**ENTREGA:** 19 DE MARÇO DE 2026

## Histórico da Revisão
| Data | Versão | Descrição | Autor |
| :--- | :--- | :--- | :--- |
| 12/03/2026 | 2.1 | Atualização das Linhas de Base do Escopo e Tempo (Inclusão APS1) | Mary / Yedda |

---

## 1. Registro de Daily Scrum
**Frequência:** Diária (nos dias de trabalho) | **Duração Máxima:** 15 min  
**Objetivo:** Gestão de tempo. Trade off. Versionamento.

| Data | Integrante | Início/Fim | O que fiz? | O que farei? | Obstáculos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 12/03 | Mary | 19:30-19:45 | Revisão de calendário de entregas e adição da APS1 ao escopo. | Conferência das atribuições pendentes na sprint 1 e preparação para entrega. | Gestão de tempo. |
| 12/03 | Yedda | 19:30-19:45 | Revisão de calendário de entregas e adição da APS1 ao escopo. | Conferência das atribuições pendentes na sprint 1 e preparação para entrega. | Gestão de tempo. |

**Consenso Técnico da Daily:**
* **Discussão:** Necessidade de inclusão imediata da modelagem técnica exigida pelo Owner (APS 1) no ciclo da Sprint 1.
* **Decisão:** Adotamos a referência técnica NoCodeStartup para modelagem de documentos Firestore, priorizando a consistência dos dados em detrimento do tempo de polimento da interface.
* **Discussão:** Calendário de entregas e desenvolvimento das sprints desalinhados.
* **Decisão:** Gestão de tempo e ajuste de desenvolvimento (inclusão da APS1 e versionamento) alinhado com o proposto no backlog sprint entregue.

---

## 2. Planejamento da Sprint 1
**Frequência:** Quinzenal | **Foco:** cadastro, login e gestão de perfil  + APS1 + RELATÓRIO + VERSIONAMENTO
**Sprint 1 - [ACHOU!]** **Período:** 06/MARÇO/2026 a 19/MARÇO/2026  
**Objetivo da Sprint:** Implementar o setup técnico, o sistema de cadastro e login, gestão de perfil e validar a arquitetura de dados através da modelagem conceitual e lógica em conformidade com os requisitos da governança do projeto.

### Itens da Iteração

| ID | Tarefa / Requisito | Responsável | Início | Fim | Proposta de Solução |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RNF** | Setup de Infraestrutura | Yedda | 04/03 | 05/03 | Inicialização do projeto React Native e instalações. (2H) |
| **RNF** | Setup de Infraestrutura | Mary | 05/03 | 07/03 | Integração com Firebase (Auth e Firestore). (2h) |
| **RNF01** | Componentes Globais (Layout) | Mary/Yedda | 05/03 | 09/03 | Criação de componentes reutilizáveis (Navbar, Footer,...) para padronização visual das interfaces. (4h) |
| **RNF01** | Arquitetura de Navegação | Yedda | 05/03 | 07/03 | Implementação do arquivo Navigation.tsx utilizando React Navigation (Stack Navigator). (1h) |
| **RF01/CU01** | Cadastro de Perfil / Conta | Yedda | 10/03 | 12/03 | Implementação das telas T1(inicial) e T2(cadastro) em React Native. (2h) |
| **RF01/CU01** | Cadastro de Perfil / Firebase | Mary | 10/03 | 12/03 | T2(cadastro) Integração com Firebase Auth para criação de credenciais e captura de dados. (3h) |
| **RF02/CU02** | Autenticação e Login | Mary/Yedda | 10/03 | 12/03 | Implementação da tela T3(login) com validação de credenciais via Firebase Auth. (4h) |
| **RF01/CU03** | Gerenciar Perfil (Identidade) | Mary/Yedda | 10/03 | 15/03 | Desenvolvimento da tela T5(perfil) e visualização de dados básicos no Firestore. (5h) |
| **APS1** | Modelagem de Dados NoSQL | Mary/Yedda | 14/03 | 16/03 | Elaboração de diagrama conceitual e lógico para Firebase baseada na referência NoCodeStartup. (6h) |
| **APS1** | Versionamento | Mary | 19/03 | 19/