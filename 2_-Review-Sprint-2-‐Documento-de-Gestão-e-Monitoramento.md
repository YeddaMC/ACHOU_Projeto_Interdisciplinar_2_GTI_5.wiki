# Documento de Gestão e Monitoramento do Projeto Interdisciplinar II - GTI

**Histórico da Revisão**

| Data | Ciclo | Descrição | Autor |
| :--- | :--- | :--- | :--- |
| 19/03/2026 | inicio | sprint 2 | Mary / Yedda |
| 02/04/2026 | fim | Review da Sprint 2 | Mary / Yedda |

---

### 1. Registro de Daily Scrum 
**Frequência:** Diária (nos dias de trabalho) | **Duração Máxima:** 15 min  
**Objetivo:** Sincronismo da equipe, resolução de impedimentos e tomada de decisão técnica.

| Data | Integrante | Início/Fim | O que fiz ontem? | O que farei hoje? | Obstáculos |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 20/03 | Mary-Ana | 18:00-18:15 | Planeamento da Sprint 2 | Formulário anuncios-Estruturação da COLEÇÃO ANÚNCIOS | Nenhum |
| 20/03 | YeddaMC | 18:00-18:15 | Planeamento da Sprint 2 | Configuração da API Cloudinary | Criação de conta e ajustes |
| 22/03 | YeddaMC | 18:00-18:15 | Configuração Cloudinary | Desenvolver TELA 6  | Sincronismo Upload vs Banco |
| 22/03 | Mary-Ana | 18:00-18:15 | Estruturação da COLEÇÃO | Testes de persistência no DB | Nenhum |
| 26/03 | Mary-Ana | 18:00-18:15 | Testes de persistência | integrar via cep e nominatim Captura de lat-lon (RF02) | Nenhum |
| 26/03 | YeddaMC | 18:00-18:15 | Desenvolvimento TELA 6 | Endereço com preechimento automatico a partir do CEP - Vincular Coordenadas à anúncios | Nenhum |
| 31/03 | Mary-Ana | 18:00-18:15 | ADS | SEED: Cadastro de Anúncios Reais | Nenhum |
| 01/04 | equipe | 18:00-18:15 | Finalização da testes do crud ( gestão de anúncios) | Elaborar Relatório de Review | --- |

**Consenso Técnico da Daily:**
**Discussão:** Inviabilidade de testar sensores de GPS real em ambiente Web/Expo Go e custos de armazenamento de imagens no Firebase.  
**Decisão:** O grupo optou pelo **Cloudinary** para garantir a otimização de imagens (incluindo formatos modernos como **WebP**) e gratuidade com bom limite de armazenamento, salvando no banco de dados a URL gerada após o upload. Implementamos backend para exclusão da imagem em caso de exclusão do anuncio. Para o GPS, decidiu-se realizar o SEED com coordenadas validadas à partir da opção de inserção do CEP para garantir a massa de dados, postergando o teste de uso do GPS.

**Discussão:** O uso das regras de planos e campos obrigatórios nesse momento dificulta a etapa de testes.

**Decisão:** Decidimos usar regras flexíveis permitindo campos em branco e ignorando diferença de níveis de usuário (planos) nessa teste. Estamos usando provisoriamente regras simplificadas para agilizar os testes de validação.
---

### 2. Planeamento da Sprint 2
**Frequência:** Quinzenal | **Foco:** Casos de Uso Críticos  
**Sprint 2 - Projeto Achou!** | **Período:** 19/03/2026 a 02/04/2026  
**Objetivo da Sprint:** Implementar o inventário de anúncios com inteligência geográfica e upload de mídia otimizada.

| ID | Tarefa / Requisito | Responsável | Início | Fim | Proposta de Solução (Detalhado) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF12 | Coleção Anúncios e Cloudinary | Mary-Ana | 19/03 | 24/03 | Criar Schema no Firestore e integrar Cloudinary para armazenamento de URLs e otimização de imagens em WebP. |
| CU07 | Criar Tela 6 (Cadastro) | YeddaMC | 24/03 | 30/03 | Interface de formulário com persistência de dados e telas de criação, visualização, edição e exclusão. |
| RF02 | Captura de Geolocalização | Mary/Yedda | 27/03 | 31/03 | Integração com ViaCEP e Nominatim para converter CEP em Lat/Long criando os respectivos campos na coleção anúncios. |
| SEED | Cadastro de Anúncios Reais | Mary-Ana | 31/03 | 01/04 | Inserção de anúncios reais no banco de dados para garantir massa crítica para validação de anúncios, criação de imagens e urls no DB, painel de gestão e testes de geolocalização. |

---

### 3. Relatório de Review e Retrospectiva

**Documento de Review - Sprint #2**

**3.1. Planejado vs. Realizado**
* **Tarefas Planejadas:** 5
* **Tarefas Concluídas:** 5
* **Justificativa de Pendências:** Embora as tarefas técnicas tenham sido concluídas, o teste de localização do usuário via GPS não foi realizado e foi postergado. A justificativa deve-se à impossibilidade técnica de validar sensores de GPS real em ambiente Expo Go ou Web. Para a realização deste teste, será necessário realizar a build do projeto e gerar o APK para instalação e validação em hardware real.

**3.2. Métricas de Esforço e Entrega**
* **Total de Horas Trabalhadas (Equipe):** 24 horas (Sendo 10h de programação focada de cada membro, totalizando 20h, somadas a 4h de discussão conjunta e remodelagem de cronograma e sprints para gestão de tempo e organização no cumprimento dos prazos acadêmicos).
* **Nº de Entregas Semanais Realizadas:** 2 (Estrutura de DB/Cloudinary e Telas de criação, visualização, edição e exclusão do anúncio).
* **Síntese das Dailys:** A equipe decidiu substituir o armazenamento pago do Firebase pelo Cloudinary para permitir a otimização automática de imagens em WebP, garantindo gratuidade com bom limite de armazenamento e requisições. Além disso, decidiu-se realizar o SEED com coordenadas validadas externamente para garantir a massa de dados, postergando o teste de uso do GPS.

### 3.3. Análise Crítica

**Dificuldades Encontradas:**
* **Limitações de Hardware e Ambiente:** Inviabilidade técnica de testar sensores de GPS no ambiente Expo Go/Web, exigindo emuladores específicos ou builds nativas. Prosseguimos o desenvolvimento usando referencia de CEP. Para a próxima etapa deveremos implementar mais dados de referencia para que o NOMINATIM gere os dados de localização de maneira mais precisa. Além de CEP vamos utilizar também endereço já que nos testes dessa etapa verificamos que CEP é uma referencia de área (devolvendo a localização mediana relacionada à toda extensão abrangida pelo mesmo) e não de ponto de localização.
* **Sincronização do Fluxo de Trabalho:** Dificuldade em manter registros atualizados em paralelo a períodos de **programação focada**. O estado de imersão no fluxo muitas vezes impossibilitou o registro imediato do andamento das tarefas, tornando complexa a precisão posterior no relato e registro das decisões técnicas tomadas nas etapas concluídas.
* **Documentação em Trabalho Colaborativo:** A adoção de **Pair Programming** dificultou o relato individual de progresso, uma vez que o foco da equipe estava direcionado à resolução conjunta de problemas, busca de soluções técnicas e construção do código .

**Lições Aprendidas:**
* **Eficiência de Dados:** A utilização de URLs geradas pós-upload no banco de dados demonstrou ser uma prática excelente para economizar recursos de processamento e simplificar o consumo de mídia pelo front-end.
* **Gestão de Metodologia:** Compreensão de que ferramentas de gestão precisam de momentos dedicados para atualização, de forma que não fragmentem o raciocínio lógico e quebrem o fluxo durante o desenvolvimento técnico. E que precisamos desenvolver o hábito de manter anotações durante a tomada de decisões já que durante o desenvolvimento temos encontrado dúvidas técnicas que não são previamente conhecidas.