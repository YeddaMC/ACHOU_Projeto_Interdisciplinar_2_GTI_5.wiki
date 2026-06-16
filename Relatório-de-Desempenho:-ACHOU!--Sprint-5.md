# Relatório de Desempenho
**Projeto:** ACHOU!  
**Sprint 5**

## Histórico da Revisão
| Data | Versão | Descrição | Autor |
| :--- | :--- | :--- | :--- |
| 28/05/2026 | 1.0 | Criação do Relatório de Desempenho (Sprint 5) - Portabilidade Web | YeddaMC & Mary Ana |

---

## 1. Resumo Executivo da Sprint 5
* **Período da Sprint:** Período: 30/Abril a 14/Maio e de 14/Maio a 28/Maio. --- (Janela temporal expandida, absorvendo o período da Sprint 6).
* **Objetivo da Sprint:** Portabilidade (RN-WEB) — Assegurar a portabilidade multiplataforma com React Native Web, reaproveitamento de lógica e deploy estável em ambiente de produção.
* **Status Geral:** Atrasado / Protelado (Gestão de Desfalques, Restrição Tripla e Replanejamento_ Versionamento V2.3)

### **Justificativa de Impacto e Governança:**
* **Gestão de Desfalques e Prazos:** Adaptação do ritmo de desenvolvimento para compensar a necessidade de dilação do prazo da sprint, gerando a necessidade do replanejamento macro para a versão 2.3. O início das atividades foi protelado, deslocando a execução física da Sprint 5 para a janela temporal originalmente reservada para a Sprint 6.
* **Gestão Estratégica via Restrição Tripla (Escopo x Tempo x Recursos):** Diante da redução temporária da força de trabalho (Recursos) por motivos de saúde, e mantendo fixa a data final da entrega acadêmica (Tempo), a equipe aplicou a governança da Restrição Tripla. Em alinhamento estratégico e sob a validação dos professores orientadores do projeto, tomou-se a decisão técnica de reduzir o Escopo não-crítico (adiando a Sprint de Marketing para o Projeto III) para concentrar 100% da capacidade operacional restante na estabilização do núcleo do MVP (Build Web e infraestrutura).

---



## 2. Indicadores de Produtividade (Métricas de Fluxo - Kanban)

### 2.1. Métricas de Tempo (Sprint 5)
* **Queue Time / Wait Time (Tempo de Espera em Fila):** 15 dias.
  * *Análise:* Tempo médio que as tarefas técnicas da Sprint 5 aguardaram estáticas no Backlog, correspondendo ao primeiro bloco da janela temporal (30 de abril a 14 de maio) em que o desenvolvimento ficou suspenso devido às contingências de saúde na equipe.
* **Cycle Time (Tempo de Ciclo):** 15 dias.
  * *Análise:* Tempo médio em que as tarefas permaneceram em desenvolvimento ativo. O fluxo de engenharia iniciou na janela real em 14 de maio e consumiu os 14 dias corridos de execução focada para a portabilidade e adaptação do ecossistema para React Native Web, encerrando-se em 28 de maio.
* **Lead Time (Tempo de Entrega):** 30 dias.
  * *Análise:* O ciclo completo da Sprint 5. Tempo total decorrido desde o ponto de compromisso original (30 de abril) até a entrega final homologada (28 de maio), capturando o impacto somado dos 15 dias de suspensão regulamentar e dos 15 dias de execução ativa.

### 2.2. Métrica de Volume (Capacidade)
* **Throughput (Vazão):** 8 tarefas concluídas.
  * *Análise:* Volume total de tarefas de infraestrutura e engenharia de software que atingiram a "Definição de Pronto" (Definition of Done - DoD) e foram integradas com sucesso ao ambiente de produção durante os 14 dias de desenvolvimento ativo desta sprint.

---

## 3. Análise de Rastreabilidade e Cruzamento de Dados

### 3.1. Planejado vs. Realizado (Escopo)
* **Tarefas Planejadas no Backlog:** 8
* **Tarefas Concluídas (Throughput):** 8
* **Taxa de Conclusão:** 100%

* **Análise de Rastreabilidade do Escopo:** O mapeamento de rastreabilidade foi consolidado através da conclusão integral das 8 issues técnicas registradas no repositório para compor o backlog da sprint:

* **Backlog da Sprint 

Meta: Assegurar a portabilidade multiplataforma , reaproveitamento total de frontend e backend com build rn web e deploy estável em ambiente de navegação.

* **#45 - BUILD-CONFIGURAÇÃO E CONSTRUÇÃO (RN-WEB)** Status: ✅ Concluída  
* **#47 - INFRAESTRUTURA  E DEPLOY STRATEGY** Status: ✅ Concluída  
* **#48 - ANÁLISES TÉCNICA** Status: ✅ Concluída  
* **#49 - RETROSPECTIVA** Status: ✅ Concluída  
* **#50 - REVIEW** Status: ✅ Concluída  
* **#51 - WORKFLOW AUTOMAÇAO CD/CI ** Status: ✅ Concluída  
* **#52 - comportamento web UX e UI ** Status: ✅ Concluída  
* **#53 - DISPONIBILIZAÇÃO DA PUBLICAÇÃO** Status: ✅ Concluída  



### 3.2. Eficiência e Esforço
* **Total de Horas Trabalhadas (Equipe):** 40 horas (Contabilizando apenas as horas focadas trabalhadas nos 15 dias de desenvolvimento ativo).
* **Nº de Entregas Semanais Realizadas:** 3 entregas na primeira semana de ativação e 5 entregas na segunda semana.
* **Relação Horas/Throughput:** 5 horas por tarefa. Média de horas de esforço necessário para pesquisar, programar, testar e publicar cada tarefa técnica.

* **Distribuição Proporcional do Esforço:**
  * **Estudos e Decisões Técnicas (Aproximadamente 50% / 20 horas):** Fase dedicada à estudo de documentação técnica, pesquisa sobre a arquitetura do React Native Web, mecanismos de conversão/tradução/agrupamento (compilação/transpilação) e comportamento estrutural de SPAs (Single Page Applications).
  * **Build Web (Aproximadamente 5% / 2 horas):** Processo automatizado e ágil de compilação do ecossistema.
  * **Deploy, Infraestrutura e Segurança (Aproximadamente 45% / 18 horas):** Absorvido por vários ciclos de exportação, publicação, despublicação e ajustes finos de infraestrutura para mitigar erros de plataforma e melhorias de UI.

---

## 4. Análise Crítica e Plano de Ação

### 4.1. Gargalos Identificados (Dificuldades Encontradas)
* **Gargalo de Recursos (Indisponibilidade por Saúde):** O principal fator de travamento do fluxo não foi técnico, mas a redução drástica da capacidade operacional (recursos humanos indisponíveis), paralisando o início da sprint.
* **Gargalo de Infraestrutura (GitHub Pages):** Desafios técnicos complexos do React Native Web para elementos HTML/CSS puros, gerando quebras de navegação e erros 404 (não encontrado) em rotas dinâmicas no GitHub Pages.

#### **Análise Visual do Fluxo de Trabalho (Gargalo):**
![Gráfico Cumulativo de Evolução das Atividades](https://drive.google.com/thumbnail?id=1RH1ipQYOZ2noTgNtKA8pFxK7zZIH9JcL&sz=w1000)
*Figura 1: Gráfico Cumulativo de Evolução das Atividades (Métricas de Linha do Tempo extraídas do GitHub).*

* **Discussão Analítica do Gráfico:** Como pode ser observado visualmente no gráfico cumulativo acima, o fluxo de desenvolvimento do sistema apresenta um patamar totalmente plano ("planalto") que se estende desde o final de abril até meados de maio. Esse comportamento em linha reta comprova graficamente o período de congelamento do projeto ocasionado pelo gargalo de recursos. Na sequência, a inclinação acentuada da linha demonstra a retomada em alta intensidade da equipe, onde o Cycle Time (tempo de desenvolvimento ativo) das 8 tarefas técnicas foi condensado de forma ágil e focado dentro dos 15 dias regulares da janela de execução ativa.

### 4.2. Estratégia de Mitigação
A equipe concentrou 100% da capacidade operacional restante dos 15 dias úteis de desenvolvimento na estabilização do Build Web e na solução definitiva dos gargalos técnicos através das seguintes ações:
* **Migração de Infraestrutura para o Cloudflare:** Plataforma adotada por possuir suporte nativo a aplicações de página única (SPA - Single Page Application), pois ele redireciona automaticamente todas as rotas para a "casca" única do arquivo HTML central, evitando que o servidor gere erros 404 ao buscar pastas que não existem fisicamente, já que o processo de build exporta tudo mas gera apenas um único arquivo real de página no servidor: o index.html. Quando o usuário clica para navegar para o Painel Admin (/admin) ou para a tela de Login (/login), essas pastas e arquivos não existem gravados de forma física no disco do servidor.
* **Automação de CI/CD (GitHub Actions):** Implementação do pipeline de build automatizado acionado a cada push estável.
* **Isolamento de Credenciais (Secrets):** Configuração de chaves de API confidenciais ocultas nas configurações do repositório, garantindo injeção segura apenas em tempo de execução de produção.

### 4.3. Lições Aprendidas na Gestão do Fluxo

* **Adaptação de Cronograma:** O registro transparente de pausas forçadas e o cálculo de dias efetivos de desenvolvimento (15 dias vs. 30 dias de ciclo total com estagnação do desenvolvimento e atraso de início) evitam distorções e falsas interpretações nas métricas de produtividade reais da equipe. Esta readequação temporal e a respectiva mudança no planejamento macro de entregas foram formalmente registradas e documentadas sob o [versionamento 2.3 ](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/5_Vers%C3%A3o-2.3-%E2%80%90-trade-off-sprint-5-%E2%80%90-cronograma)do ecossistema, garantindo a governança e o histórico de evolução do projeto frente às contingências.

* **Gerenciamento de Crise:** Projetos de software precisam saber operar a Restrição Tripla e manter a qualidade na entrega de valor. Adiar uma entrega futura periférica (Sprint 6) protege a integridade e estabilidade da infraestrutura central que está sendo entregue na Sprint 5 e reequilibra o vetor do projeto, restabelecendo a estabilidade e a governança entre as restrições conflitantes conforme ilustrado na estrutura a seguir:


       ```text
             [TEMPO] (Fixo/Inalterável)
               /\
              /  \
             /    \
            /______\
   [RECURSOS]      [ESCOPO] 
 (indisponibilidade  (Variável de Ajuste - reduzido sem prejuízo técnico)
    temporária)      (Sprint 6 adiada para o Projeto III)

      

