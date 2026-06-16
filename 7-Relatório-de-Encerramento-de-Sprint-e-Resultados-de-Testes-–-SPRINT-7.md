# 🚀 Relatório de Encerramento de Sprint e Resultados de Testes – SPRINT 7

## 📅 1. Identificação da Sprint
* **Sprint:** Sprint 7 – Validação e Testes de Aceite (UAT - Teste de Aceitação do Usuário)
* **Período:** 28 de Maio a 11 de Junho de 2026
* **Regime de Trabalho:** Presencial com apoio síncrono para validação cruzada
* **Status Geral:** **CONCLUÍDA** ### 🎯 Objetivo e Metas Técnicas
 Concluídos o núcleo de geolocalização e a portabilidade na Sprint 5, o objetivo deste ciclo foi homologar os critérios de aceite para garantir que o sistema atenda não somente aos critérios técnicos de desenvolvimento, mas também, e **primordialmente**, aos requisitos do usuário, validando a **entrega de valor.**
---

## 📋 2. Sprint Backlog Priorizado e Status de Execução
Com base nas abordagens metodológicas estipuladas (Caixa Preta, Caixa Branca e Caixa Cinzenta), todos os cenários de teste foram executados. **Fora os erros explicitamente apontados e corrigidos nesta documentação, nenhum outro erro foi detectado**.

| ID | Cenário de Teste / Abordagem | Funcionalidade Avaliada | Critério de Aceite / Descrição Técnica | Estado Final |
| :--- | :--- | :--- | :--- | :--- |
| **Cenário de Teste 01** | **Teste Multiplataforma (Web vs Mobile)**<br>_Abordagem: Caixa Preta_ | Portabilidade (Build RN Web / Cloudflare) | Validar se o sistema executa de forma idêntica no navegador e no mobile, sem quebras de layout, garantindo o reuso de lógica e persistência. | **✅ CONCLUÍDO** |
| **Cenário de Teste 02** | **Teste de Fluxo de Geolocalização**<br>_Abordagem: Caixa Preta_ | APIs ViaCEP e Nominatim | Garantir que a inserção do CEP realiza o autopreenchimento correto e que o Nominatim converte com precisão o endereço em coordenadas de Latitude e Longitude. | **✅ CONCLUÍDO** |
| **Cenário de Teste 03** | **Teste do Motor de Busca Hiperlocal**<br>_Abordagem: Caixa Cinzenta_ | Indexação GeoHash e Cálculo Haversine | Validar se o motor filtra e exibe os anúncios dentro do raio selecionado (500m a 8km), calculando a distância linear exata usando a fórmula de Haversine. | **✅ CONCLUÍDO** |
| **Cenário de Teste 04** | **Teste de Controle de Acesso (RBAC)**<br>_Abordagem: Caixa Branca_ | Regras de Segurança e Papéis | Forçar tentativas de acesso a rotas administrativas e modificações de dados no banco com usuários comuns para validar o bloqueio do Firebase para perfis sem a Claim de Admin. | **✅ CONCLUÍDO** |
| **Cenário de Teste 05** | **Teste do Fluxo de Moderação**<br>_Abordagem: Caixa Preta_ | Painel Admin (Aprovações/Denúncias) | Cadastrar um anúncio, emitir uma denúncia a partir de um usuário consumidor, acessá-la pelo Painel Admin, aplicar a moderação e verificar se o filtro de status "Aprovado" barrou o item na busca pública. | **✅ CONCLUÍDO** |
| **Cenário de Teste 06** | **Teste de Conversão e Mídia**<br>_Abordagem: Caixa Preta_ | Links Externos e Imagens (Cloudinary) | Verificar se o clique no botão abre o WhatsApp direto com o link de conversão configurado e se as mídias dos anúncios foram otimizadas e renderizadas via Cloudinary. | **✅ CONCLUÍDO** |

---

## 📊 3. Matriz de Erros e Correções (Bug Tracking)
Cumprindo estritamente a *Definition of Done (DoD)* estabelecida para o fechamento do ciclo, segue o mapeamento detalhado das inconformidades identificadas na validação cruzada e suas respectivas resoluções técnicas aplicadas em ambiente de staging e produção:

### BUG-01: Desconforto de UI/UX na Navbar (Multiplataforma)
* **Origem:** Cenário de Teste 01 – Teste Multiplataforma (Web vs Mobile)
* **Descrição do Erro:** Durante a renderização da interface responsiva em telas de pequeno porte (smartphones), a Navbar superior apresentava um acúmulo excessivo de ícones. Isso resultou em estrangulamento de layout, sobreposição de ícones e um claro desconforto de usabilidade (UX).
* **Solução Implementada:** Desenvolvimento e injeção de um Custom Hook dedicado ao gerenciamento de viewport. O componente intercepta as dimensões da tela em tempo de execução e, para dispositivos móveis ou janelas reduzidas, desloca dinamicamente a barra de navegação e os ícones de ação para a parte inferior da interface (padrão Bottom Tab Navigation), otimizando a ergonomia e acessibilidade.
* **Adicionalmente realizamos uma otimização de UI alterando o Grid com base em dados de  IHC:_**

 Alteração do layout de listagem de 3 para 4 colunas justificados pelas:

 **Lei de Hick** (que indica que a organização limpa reduz o tempo de tomada de decisão) e no

 **Princípio da Proximidade da Gestalt** Ao aproximar reduzimos a sobrecarga cognitiva e otimizamos a velocidade de escaneabilidade visual do usuário na busca por anúncios.
* **Status:** 🟢 **Corrigido e Validado**

### BUG-02: Quebra de Fluxo de Navegação ao Favoritar (Autenticação)
* **Origem:** Cenário de Teste 05 – Teste do Fluxo de Moderação / Jornada do Consumidor
* **Descrição do Erro:** Caso um usuário não autenticado (visitante) clicasse na ação de "Favoritar" ou "Denunciar" um anúncio, o sistema interceptava corretamente a ação e redirecionava o usuário para a tela de Login ou Criação de Conta. No entanto, após concluir a autenticação com sucesso, a aplicação perdia a referência da jornada e deixava de retornar o usuário para a página do anúncio original em que ele estava navegando.
* **Solução Implementada:** Ajuste na arquitetura de rotas do roteador nativo. Passou-se a encapsular o estado da tela de origem por meio de um parâmetro dinâmico (Return To) na rota de autenticação. Ao finalizar o login/cadastro com sucesso, o fluxo intercepta essa propriedade e força o redirecionamento automático de volta para o anúncio de origem, preservando a intenção de ação do usuário.
* **Status:** 🟢 **Corrigido e Validado**

### BUG-03: Contraste Indevido no Tema Escuro (Filtros da Tela Inicial)
* **Origem:** Cenário de Teste 06 – Teste de Conversão e Mídia / UI Dark Mode
* **Descrição do Erro:** Ao alternar o ecossistema para o Dark Mode (Modo Escuro), o cartão contendo os filtros de busca hiperlocal na tela inicial mantinha variáveis cromáticas estáticas da tipografia. Isso resultou em textos com baixo contraste sobre o fundo escuro, impossibilitando a leitura legível das categorias de filtragem.
* **Solução Implementada:** Correção e mapeamento do arquivo de estilização global do tema escuro. As propriedades de cor de texto (`color`) dentro do componente de cartão de filtros foram devidamente atreladas ao token dinâmico de cor do tema da aplicação, atualizando-se para tons claros de alta legibilidade quando o Dark Mode é acionado.
* **Status:** 🟢 **Corrigido e Validado**

---

## 🛡️ 4. Validação da Definição de Pronto (Definition of Done - DoD)
Todos os requisitos para consolidação formal de "Pronto" foram rigorosamente satisfeitos:

1. **Registro de Severidade:** Os 3 bugs encontrados foram documentados e saneados imediatamente antes do congelamento do código para entrega do MVP.
2. **Matriz de Erros:** Consolidada na seção 3 deste documento para fins de governança e auditoria.
3. **Validação Cruzada:** A execução dos cenários de teste foi feita alternadamente pela equipe e usuários selecionados da massa de testes, reduzindo a possibilidade de vícios de desenvolvimento.

---
[IMAGENS](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/7_-IMAGENS-SPRINT-7)