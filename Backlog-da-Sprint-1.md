# 1_ Relatório de Abertura Sprint 1

🚀 Relatório de Abertura de Sprint 1

📅 Identificação da Sprint

* **Sprint:** Sprint 1 – Setup de Ambiente, Sistema de Usuários e Fundação de Identidade


🎯 Objetivo de Negócio e Metas Técnicas

O objetivo central desta sprint é estabelecer a fundação estrutural do projeto, configurando o ambiente base de desenvolvimento móvel e integrando os serviços essenciais de backend e banco de dados NoSQL. Este ciclo foca na implementação do fluxo inicial da jornada do usuário, compreendendo as interfaces inicial, o sistema de criação de contas e o mecanismo de autenticação segura e adicionalmente a entrega da primeira atividade prática supervisionada (APS1).

Principais Focos de Entrega:
* Configurar o ecossistema inicial de desenvolvimento em React Native e as credenciais do Firebase.
* Desenvolver componentes globais reutilizáveis e a arquitetura de navegação.
* Implementar as interfaces operacionais de cadastro e autenticação integradas ao Firebase Auth.
* APS1 modelagem conceitual e lógica do banco de dados Não-Relacional (Firestore).



📋 Sprint Backlog Priorizado

| ID | Item de Entrega / Abordagem Técnica | Funcionalidade Avaliada | Critério de Aceite / Descrição Técnica | Prioridade | Estado Inicial |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **RNF** | Setup de Infraestrutura<br>Abordagem: Configuração de Infraestrutura | Inicialização do Projeto | Inicialização do projeto React Native e instalações do ecossistema base. (2h) | Altíssima | ⬜ PENDENTE |
| **RNF** | Setup de Infraestrutura<br>Abordagem: Configuração de Infraestrutura | Integração com Backend | Integração completa com o Firebase para os serviços de Auth e Firestore. (2h) | Altíssima | ⬜ PENDENTE |
| **RNF01** | Componentes Globais (Layout)<br>Abordagem: Componentização e Arquitetura | Padronização Visual | Criação de componentes reutilizáveis (Navbar, Footer, etc.) para padronização visual das interfaces. (4h) | Alta | ⬜ PENDENTE |
| **RNF01** | Arquitetura de Navegação<br>Abordagem: Componentização e Arquitetura | Fluxo de Rotas | Implementação do arquivo `Navigation.tsx` utilizando React Navigation (Stack Navigator). (1h) | Altíssima | ⬜ PENDENTE |
| **US01** | Cadastro de Perfil / Conta<br>Abordagem: Desenvolvimento de Funcionalidades | Interface de Cadastro | Implementação das telas T1 (inicial) e T2 (cadastro) em ambiente React Native. (2h) | Altíssima | ⬜ PENDENTE |
| **US01** | Cadastro de Perfil / Firebase<br>Abordagem: Integração de Sistemas | Persistência de Cadastro | Integração da tela T2 com Firebase Auth para criação de credenciais e captura de dados. (3h) | Altíssima | ⬜ PENDENTE |
| **US02** | Autenticação e Login<br>Abordagem: Desenvolvimento de Funcionalidades | Sistema de Acesso | Implementação da tela T3 (login) com validação de credenciais via Firebase Auth. (4h) | Altíssima | ⬜ PENDENTE |
| **US03** | Gerenciar Perfil (Identidade)<br>Abordagem: Desenvolvimento de Funcionalidades | Visualização de Perfil | Desenvolvimento da tela T5 (perfil) e exibição de dados básicos recuperados do Firestore. (5h) | Alta | ⬜ PENDENTE |
| **APS1** | Modelagem de Dados NoSQL<br>Abordagem: Modelagem NoSQL | Arquitetura de Dados |APS1 modelagem conceitual e lógica do banco de dados Não-Relacional (Firestore). (6h) | Altíssima | ⬜ PENDENTE |
| **APS1** | Versionamento<br>Abordagem: Governança de Código | Documentação de Dados | Ajustes finais, versionamento no repositório e entrega via SUAP. (2h) | Alta | ⬜ PENDENTE |

🛡️ Definição de Pronto (Definition of Done - DoD)

Para que os itens deste backlog sejam considerados formalmente "Concluídos" ao final da Sprint 1, eles deverão cumprir os seguintes requisitos:
* Ambiente de desenvolvimento local inicializado e build nativo executando sem erros críticos de compilação.
* Conexão com Firebase estabelecida com persistência ativa e comunicação de autenticação validada.
* Telas iniciais e componentes globais isolados e de acordo com a identidade visual base. 
* Arquivo de rotas isolado permitindo a transição e navegação fluida entre os fluxos configurados.
* Documentação do modelo NoSQL publicados na Wiki do repositório e entregue via SUAP.