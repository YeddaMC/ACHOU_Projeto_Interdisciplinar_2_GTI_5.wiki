# 🚀 Relatório de Abertura de Sprint 7

## 📅 Identificação da Sprint
* **Sprint:** Sprint 7 – Validação e Testes de Aceite (UAT)
* **Período:** 28 de Maio a 11 de Junho de 2026
* **Regime de Trabalho:** Presencial com apoio síncrono para validação cruzada

---

## 🎯 Objetivo de Negócio e Metas Técnicas
O objetivo central desta sprint é garantir a estabilidade, segurança e integridade multiplataforma do ecossistema do projeto. Após a consolidação do núcleo técnico de geolocalização e o encerramento do desenvolvimento da portabilidade na Sprint 5, este ciclo foca em homologar os critérios de aceitação e mitigar vulnerabilidades antes da entrega final do MVP.

**Principais Focos de Entrega:**
1. Validar a integridade visual e funcional no ambiente Web (Cloudflare) em sincronia com o comportamento Mobile.
2. Homologar a precisão matemática e de indexação espacial do motor de busca hiperlocal.
3. Certificar o isolamento da Área Administrativa e o bloqueio estrito via regras de segurança de banco de dados (RBAC).

---
### 🏷️ Legenda: Abordagens e Metodologias de Teste

Para facilitar a rastreabilidade e o entendimento da execução do plano de testes, utilizamos três abordagens metodológicas distintas com base no nível de acesso ao sistema:

* **⬛ Caixa Preta (Black Box):** - *Conceito:* O testador não possui qualquer conhecimento ou acesso ao código-fonte, arquitetura interna ou banco de dados. O sistema é tratado como uma "caixa escura".
  - *Foco:* Validação puramente funcional e de experiência do usuário (UX). Insere-se um dado na interface (UI) e avalia-se se a saída atende aos requisitos de negócio esperados.

* **⬜ Caixa Branca (White Box):** - *Conceito:* O testador possui acesso total ao código-fonte, lógica de programação, caminhos de execução (`if/else`), arquivos de configuração e estrutura interna. A caixa é "transparente".
  - *Foco:* Validação estrutural e de segurança. Avalia se as instruções de código, segurança de rotas e restrições de escrita no banco de dados estão blindadas contra vulnerabilidades.

* **🔲 Caixa Cinzenta (Gray Box):** - *Conceito:* Abordagem híbrida. O testador possui conhecimento parcial da estrutura dos bastidores (conhece a modelagem do banco de dados, fluxo de dados e APIs), mas opera a execução focado na interface externa.
  - *Foco:* Integração de dados. O teste é disparado pela interface do usuário, mas o resultado é auditado inspecionando diretamente os logs do servidor, requisições de rede ou tabelas do banco de dados para checar a exatidão dos processos.

---

## 📋 Sprint Backlog Priorizado

| ID | Cenário de Teste (CT) / Abordagem Técnica | Funcionalidade Avaliada | Critério de Aceite / Descrição Técnica | Prioridade | Estado Inicial |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT01** | **Teste Multiplataforma (Web vs Mobile)**<br>*Executor:* Desenvolvedor<br>*Abordagem:* Caixa Preta (Interface e Layout) | Portabilidade (Build RN Web / Cloudflare) | Validar se o sistema executa de forma idêntica no navegador e no mobile, sem quebras de layout, garantindo o reuso de lógica e persistência. | Altíssima | ⬜ PENDENTE |
| **CT02** | **Teste de Fluxo de Geolocalização**<br>*Executor:* Usuário (Massa de Testes)<br>*Abordagem:* Caixa Preta (Validação de Entrada/Saída) | APIs ViaCEP e Nominatim | Garantir que a inserção do CEP realiza o autopreenchimento correto e que o Nominatim converte com precisão o endereço em coordenadas de Latitude e Longitude. | Altíssima | ⬜ PENDENTE |
| **CT03** | **Teste do Motor de Busca Hiperlocal**<br>*Executor:* Desenvolvedor<br>*Abordagem (Caixa Cinzenta: Valida interface e log de dados) | Indexação GeoHash e Cálculo Haversine | Validar se o motor filtra e exibe os anúncios dentro do raio selecionado (500m a 8km), calculando a distância linear exata usando a fórmula de Haversine. | Altíssima | ⬜ PENDENTE |
| **CT04** | **Teste de Controle de Acesso (RBAC)**<br>*Executor:* Desenvolvedor<br>*Abordagem:* (Caixa Branca: Injeção de requisições e regras) | Regras de Segurança e Papéis | Forçar tentativas de acesso a rotas administrativas e modificações de dados no banco com usuários comuns para validar o bloqueio do Firebase para perfis sem a Claim de Admin. | Altíssima | ⬜ PENDENTE |
| **CT05** | **Teste do Fluxo de Moderação**<br>*Executor:* Usuário e Administrador<br>*Abordagem:* Caixa Preta (Simulação de Fluxo de Ponta a Ponta) | Painel Admin (Aprovações/Denúncias) | Cadastrar um anúncio, emitir uma denúncia a partir de um usuário consumidor, acessá-la pelo Painel Admin, aplicar a moderação e verificar se o filtro de status "Aprovado" barrou o item na busca pública. | Alta | ⬜ PENDENTE |
| **CT06** | **Teste de Conversão e Mídia**<br>*Executor:* Usuário<br>*Abordagem:* Caixa Preta (Funcionalidade e Integração Visual) | Links Externos e Imagens (Cloudinary) | Verificar se o clique no botão abre o WhatsApp direto com o link de conversão configurado e se as mídias dos anúncios foram otimizadas e renderizadas via Cloudinary. | Alta | ⬜ PENDENTE |

---

## 🛡️ Definição de Pronto (Definition of Done - DoD)
Para que os itens deste backlog sejam considerados formalmente "Concluídos" ao final do ciclo, eles deverão cumprir os seguintes requisitos:
* Evidência de execução anexada (prints de tela, logs ou pequenos trechos de gravação).
* Registro individual de bugs encontrados catalogados com nível de severidade na issue de rastreamento (individual por teste).
* Matriz de Erros/Correções devidamente preenchida para compor o Relatório de Testes Final.
* Validação cruzada (um integrante executa o teste planejado por outro para evitar viés).