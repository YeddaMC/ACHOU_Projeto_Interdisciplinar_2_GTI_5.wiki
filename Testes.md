#  Testes 

Esta seção define as estratégias e o planejamento para garantir a qualidade, a funcionalidade e a aceitação do sistema. 

##  Estratégia de Teste 

A estratégia principal será o **Teste de Caixa Preta (Black Box Testing)**, focado nos requisitos e nas interações do usuário, sem a necessidade de inspecionar a estrutura interna do código. O objetivo é validar que o sistema se comporta como esperado, tanto em cenários de sucesso quanto de erro. 

##  Casos de Teste de Caixa Preta 

Os Casos de Teste de Caixa Preta serão baseados nos Requisitos Funcionais (RFs) e nas classes críticas do sistema (Seção 6), cobrindo as principais funcionalidades dos papéis de Empreendedor e Consumidor.

| Módulo/Cenário | Requisito /Método | Caso de Teste | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **Autenticação (Conta_Usuario)** | REF01 / CU01 (cadastrar) | CT01: Cadastro com Dados Únicos Repetidos | Tentar cadastrar novo usuário com um email ou cpf já existente. |
| **Autenticação (Conta_Usuario)** | REF01 / CU02 (logar) | CT02: Login com Credenciais Inválidas | Tentar realizar o login com e-mail válido, mas senha incorreta. |
| **Cadastro (Perfil_Negocio)** | REF04 / CU07 (publicar) | CT03: Publicação com WhatsApp Inválido | Tentar publicar um Perfil_Negocio com um número de whatsapp que não cumpra o formato de validação (Ex: campo vazio, ou menos de 8 dígitos). |
| **Busca (Perfil_Negocio)** | REF02 / CU04 (buscar) | CT04: Busca por Filtros | Realizar uma busca inserindo múltiplos filtros (Ex: Categoria + Acessibilidade + Proximidade GPS). |
| **Interação (Favorito)** | REF02 / CUC-02 (favoritar) | CT05: Favoritar/Desfavoritar | Um Consumidor deve conseguir favoritar e, em seguida, desfavoritar o mesmo Perfil_Negócio. |
| **Segurança** | RNF SEG01 (senhaHash) | CT06: Verificação de Segurança de Senha | Tentar acessar o banco de dados diretamente e verificar se o campo senhaHash está criptografado (não legível) no registro do CT01. |

##  Testes de Aceitação do Usuário (UAT) 

O Teste de Aceitação garantirá que o sistema seja funcional e útil para as partes interessadas, independentemente da equipe de desenvolvimento.

| Categoria de Aceitação | Stakeholders Envolvidos | Objetivo Principal | Critérios de Sucesso |
| :--- | :--- | :--- | :--- |
| **Teste Alfa (Interno)** | Desenvolvedores diferentes dos que criaram o módulo. | Validar a integração entre os Módulos (Classes) e a ausência de bugs críticos antes da entrega. | 95% dos Casos de Teste (Seção 7.2) concluídos com sucesso. |
| **Teste Beta (Funcional)** | Usuários reais (1 Empreendedor e 1 Consumidor) e o Cliente/Gerente de Produto. | Garantir que o fluxo de trabalho de ponta a ponta (cadastro até a busca/favorito) atenda às expectativas do negócio. | Os usuários devem conseguir realizar todas as ações de seus respectivos Casos de Uso (Seção 5) sem confusão ou falhas. |
| **Teste de Usabilidade** | Programadores e Usuários (avaliando o front-end React Native). | Avaliar a interface do usuário (UI) e a experiência do usuário (UX) em termos de clareza, navegação e performance em dispositivos móveis. | O aplicativo deve obter uma pontuação de usabilidade mínima (Ex: 8/10) em critérios como tempo de resposta e facilidade de localização de recursos. |