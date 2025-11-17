# 8. Cronograma

| Fase | Duração (Semanas) | HORAS (Total/ Semanal) | Foco Principal de Desenvolvimento | Distribuição de Tempo | Checklist de Tarefas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Semana 1-4 | 60h / 15h | **Setup, Infraestrutura** | Firebase & Autenticação: 15h | ◻ Repositório e Ambientes configurados. |
| | | | | Configuração Firebase: 15h (Criação do projeto, inicialização de Auth/Firestore). | ◻ Projeto Firebase criado e vinculado. |
| | | | | UI/UX (Login/Cadastro): 15h (RNF USU01) | ◻ Telas de Auth prontas. |
| | | | | Backend Auth (Firebase): 15h (Integração do firebase.auth() para Login/Cadastro - REF01/CU01/CU02) | ◻ Lógica de Auth Core funcional. |
| | | | | **[ENTREGA 1]** | |
| **2** | Semana 5-8 | 60h / 15h | **Segurança, BD Firestore & Gestão Pessoal** | Criação do BD (Firestore): 15h (Estrutura da Collection Conta_Usuario, Regras de Segurança). | ◻ Coleção Conta_Usuario (Firestore) criada. |
| | | | | Segurança Core: 15h (Garantir TLS/HTTPS RNF-SEG02 e Regras de Leitura/Escrita). | ◻ Regras de BD (Segurança) definidas. |
| | | | | Gestão de Conta: 15h (Atualização de dados, Exclusão lógica/física). | ◻ Funções de atualizarDados() prontas. |
| | | | | **[ENTREGA 2]** | |
| **3** | Semana 9-12 | 60h / 15h | **Core Business: Cadastro Empreendedor (Perfil_Negocio)** | Criação BD (Perfil_Negocio): 15h (Coleção, Regras de unicidade FK idUsuario). | ◻ Coleção Perfil_Negocio (Firestore) criada. |
| | | | | CRUD do Negócio: 20h (Cloud Functions/Frontend para publicar(), editar() - REF04/CU07). | ◻ publicar() e editar() do Negócio funcionais. |
| | | | | Geolocalização & Upload: 15h (Integração com API de Mapas RN, Firebase Storage para Imagem). | ◻ Localização e Storage integrados. |
| | | | | Documentação Técnica (C): 10h. (APIs e Modelos de Dados Firestore/Functions). | ◻ Documentação dos Schemas do BD. |
| | | | | **[ENTREGA 3]** | |
| **4** | Semana 13-16 | 60h / 15h | **Core Business: Busca e Interação** | Busca Georreferenciada: 25h (Lógica de Proximidade no Frontend/Functions e otimização - REF02/CU04). | ◻ Lógica de buscar() por Proximidade implementada. |
| | | | | UI (Busca/Detalhes): 15h (RNF DES01). | ◻ Telas de Busca/Detalhes prontas. |
| | | | | Interação: 10h (Favoritos, Redirecionamento WhatsApp REF02/CUC-02). | ◻ Funções de Favorito e Conversão prontas. |
| | | | | Testes (Funcional/Desempenho): 10h (CT04, CT05, RNF DES02). | ◻ Testes de Busca e Interação executados. |
| **5** | Semana 17-20 | 60h / 15h | **Refinamento, Testes Finais e Documentação Final** | Refinamento/Otimização Final: 20h (Revisão de performance, RNF-DES01). | ◻ Código otimizado e limpo. |
| | | | | Testes de Aceitação e Correção de Bugs: 25h (Simulação, Correções). | ◻ Testes de Aceitação simulados e documentados. |
| | | | | Consolidação Documentação Final (RNF MAN01): 15h. | ◻ Documentação do Projeto (Completa) concluída e revisada. |
| **TOTAL** | **20 Semanas** | **300 horas** | **MVP Completo e Documentado** | **Total de 300 Horas de Trabalho** | ◻ MVP Entregue (Código + Documentação Final). |