# Análise de Revisão

**Projeto:** ACHOU! App  
**Sprint 5:** PORTABILIDADE (RN-WEB)  
**Período:** 30/04/2026 a 28/05/2026 *(Ciclo Expandido)* **Equipe:** YeddaMC & Mary-Ana-Carvalhais-Carneiro  

## 1. 📅 Registro de Diários

| Dados | Responsável | O que fiz? | O que farei hoje | Bloqueios / Decisões Técnicas |
| :--- | :--- | :--- | :--- | :--- |
| **13/04** | YeddaMC | Finalização da Sprint 4 - Gov e Mod. | Testes Web para Build Web Release. | **Bloqueios:** Nenhum. |
| **13/04** | Mary Ana | Finalização da Sprint 4 - Gov e Mod. | Verificação Web via Expo (localhost) para identificar possíveis quebras de fluxo de navegação em ambiente Web. | **Bloqueios:** Nenhum. |
| **20/04** | Equipe | Build expo export. | Publicação no Pages. | **Bloqueios:** Nenhum. |
| **28/04** | Equipe | Testes de publicação web. | Reiniciaremos build e deploy. | **Bloqueios:** Quebra de navegação no GitHub Pages. |
| **30/04** | Equipe | Pesquisa. Discussão técnica. Novo build e deploy no Cloudflare. | Reunião para versionamento e adaptação da entrega. | **Bloqueios:** Devido a questões de saúde o desenvolvimento do sprint 5 e das entregas subsequentes foi impactado.<br><br>**Decisões Técnicas:** Após reunião com os professores orientadores para o acompanhamento do projeto, realizamos uma reunião da equipe para elaborar uma nova versão do planejamento (documento versionado), girando em torno do Triângulo de Gestão (Escopo x Tempo x Custo) para garantir a qualidade da entrega (Versão 2.3). |

---

## 2. 📋 Itens da Iteração (Backlog da Sprint 5)

Foco: Assegurar a portabilidade multiplataforma (React Native Web), reaproveitamento de lógica e deploy estável em ambiente de navegação.

* **#45 - CONFIGURAÇÃO E CONSTRUÇÃO (RN-WEB)** Status: ✅ Concluída  
* **#47 - INFRAESTRUTURA  E DEPLOY STRATEGY** Status: ✅ Concluída  
* **#48 - ADR & DOCUMENTAÇÃO TÉCNICA** Status: ✅ Concluída  
* **#49 - RETROSPECTIVA** Status: ✅ Concluída  
* **#50 - DIÁRIO** Status: ✅ Concluída  
* **#51 - ANÁLISE** Status: ✅ Concluída  
* **#52 - comportamento web e configurações de visualização** Status: ✅ Concluída  
* **#53 - AÇÕES - IMPLEMENTAÇÃO - PUBLICAÇÃO** Status: ✅ Concluída  

---

## 3. 📝 Relatório de Revisão e Retrospectiva

### 3.1 Planejado vs. Realizado

* **Total de Tarefas Planejadas:** 8  
* **Total de Tarefas Concluídas:** 8  
* **Status:** 100% de conclusão do escopo mapeado para portabilidade e infraestrutura Web da Sprint 5.  
* **Ajustes de Escopo:** * *F10_Marketing_e_Metricas:* Supressão estratégica e realocação das ações de divulgação para a fase futura de monetização (Projeto III).  
  * *Justificativa:* Devido à contingência de saúde na equipe, o período que seria destinado ao marketing foi fundido e dilatado na Sprint 5 para concentrar 100% dos esforços na resolução de incompatibilidades do Build Web, assegurando o núcleo técnico essencial do MVP.

### 3.2 Síntese de Decisões Técnicas

* **Cross-Platform com React Native Web:** Decisão por manter uma base de código unificada para mitigar a barreira de instalação do APK e não disponibilização de desenvolvimento para IOS, garantindo o reuso total da lógica de geolocalização e persistência de dados direto no navegador.  
* **Deploy Strategy Automatizado via Cloudflare:** Definição e configuração do pipeline de publicação no Cloudflare para contornar problemas de roteamento de links dinâmicos e quebras de navegação enfrentados inicialmente no GitHub Pages.
* **Automação com Actions para Deploy e Sincronização:** Configuração de fluxos de CI/CD via GitHub Actions para automatizar o build e o deploy do React Native Web no Cloudflare, eliminando processos manuais e garantindo que toda atualização na branch principal seja publicada de forma síncrona.
* **Uso de Secrets para Segurança de Chaves de APIs:** Centralização e isolamento de tokens sensíveis (como credenciais do Firebase e Cloudinary) nas [Secrets](https://github.com/YeddaMC/ACHOU_Projeto_Interdisciplinar_2_GTI_5/wiki/SPRINT-5-_-Guia-de-Deploy:-Expo-Web---Cloudflare-Pages-via-GitHub-Actions) do repositório do GitHub. Isso impede a exposição de dados sensíveis no código-fonte público e garante a injeção segura dessas variáveis apenas durante o processo de build em ambiente de produção.

### 3.3 Análise Crítica: Dificuldades e Aprendizados

* **Dificuldades Encontradas:** * *Quebra de Navegação em Produção:* Desafios na persistência de rotas ao tentar realizar o deploy do build web exportado dentro do ambiente do GitHub Pages, exigindo mudança estratégica de hospedagem.  

* **Quebra de Navegação em Produção:** Desafios na persistência de rotas ao tentar realizar o deploy do build web exportado dentro do ambiente do GitHub Pages. Precisamos aprofundar o entendimento técnico sobre como a arquitetura do React Native Web compila (converte), transpila (traduz) e "empacota" (agrupa) os componentes nativos em elementos HTML/CSS puros para renderização no navegador para diagnosticar as falhas de roteamento e fundamentar a mudança estratégica de hospedagem.

O Cloudflare, diferentemente do Pages, possui suporte nativo a aplicações de página única (SPA - Single Page Application), pois ele redireciona automaticamente todas as rotas para a "casca" única do arquivo HTML central, evitando que o servidor gere erros 404 ao buscar pastas que não existem fisicamente já que o processo de build exporta tudo mas gera apenas um único arquivo real de página no servidor: o index.html.
Quando o usuário clica para navegar para o Painel Admin (/admin) ou para a tela de Login (/login), essas pastas e arquivos não existem gravados no disco do servidor.


  * *Gestão de Desfalques e Prazos:* Adaptação do ritmo de desenvolvimento para compensar a necessidade de dilação do prazo da sprint, gerando a necessidade do replanejamento macro para a versão 2.3.  

* **Gestão Estratégica via Restrição Tripla (Escopo x Tempo x Recursos):** Diante da redução temporária da força de trabalho (Recursos) por motivos de saúde, e mantendo fixa a data final da entrega acadêmica (Tempo), a equipe aplicou a governança da Restrição Tripla. Em alinhamento estratégico e sob a validação dos professores orientadores do projeto, tomou-se a decisão técnica de reduzir o Escopo não-crítico (adiando a Sprint de Marketing para o Projeto III) para concentrar 100% da capacidade operacional restante na estabilização do núcleo do MVP (Build Web e infraestrutura).

  * *Resiliência e Flexibilidade Ágil:* Uso de reuniões profundas de realinhamento técnico em substituição a atualizações curtas para contornar impedimentos severos de saúde na equipe.