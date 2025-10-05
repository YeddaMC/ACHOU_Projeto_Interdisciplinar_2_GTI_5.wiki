# Estudo do Protótipo

## Fluxo Comum (Telas 1, 2, 3, 4)

| Tela | Elementos Visuais e Foco | Navegação e Regra (RBAC) |
| :--- | :--- | :--- |
| **1** | Imagem/Logo ACHOU!. Botões claros | 1. "Criar Minha Conta" (Geral, para ambos os atores). 2. "Já Tenho Conta (Login)". Foco no Cadastro (CU05): O usuário deve sempre começar a criar a conta por aqui. |
| **2** | Cadastro (Início) - Escolha do Papel (Tipo de perfil que ira definir o fluxo.) Pergunta Central: "Qual o seu objetivo com o ACHOU!?" Botões Grandes de Escolha: 1. "Sou Consumidor (Quero Buscar Negócios)" 2. "Sou Empreendedor (Quero Anunciar)" | Regra Fundamental (RBAC - Controle de Acesso Baseado em Papéis): Essa tela define o tipo Perfil (Consumidor ou Empreendedor) antes da criação final da conta. |
| **3** | Cadastro (Finalização) Campos: Nome/CPF/Endereço/ data de nascimento/-E-mail/ Senha.( Confirmar)/contato whatsapp/ ⃣x aceito/declaro que li e concordo-/(tela 11 LGPD) Botão: "Criar Conta". | Criação da Conta: Tela 3.1 = modal. Sucesso → segue para o fluxo do tipo de perfil criado. |
| **4** | Login (Direcionamento) Campos: E-mail, Senha. Botões: "Entrar". "Entrar com Google". Tela 4.1 = modal/Sucesso ou erro. | Direcionamento (RBAC): (Controle de Acesso Baseado em Papéis) Após o Login, o sistema verifica o tipoPerfil e direciona: Consumidor → Tela 5 Empreendedor → Tela 8. |

---

## Fluxo Consumidor (Telas 5, 6, 7)

| Tela | Elementos Visuais e Foco | Navegação |
| :--- | :--- | :--- |
| **5** | Tela de Busca (Home) Geolocalização (usar atual?) Barra de Busca no topo. Tags/Botões de Filtro (Ex: Promoções,Alimentação, Serviços) abaixo da barra. Área do Mapa (exibindo localização atual e pinos de negócio). Lista de Resultados (Cards scrolláveis mostrando nome, distância - ex: 1.5 km). | O usuário clica em um Card → Tela 6 (Detalhes do Negócio). |
| **6** | Detalhes do Negócio Imagem do negócio. Nome e Descrição. Informações: Endereço, Horário, Categoria, Distância. Botões de Ação Grandes: 1. "Ligar/WhatsApp" (RF08) 2. "Traçar Rota" (Abre app externo, RF07). Botão KPI: "Este Catálogo Foi Útil?" tela 6 é um Template (ou molde) que será preenchido com as informações (dados) salvas na base de dados (banco de dados). | Navegação Externa (WhatsApp / Google Maps). |
| **7** | Perfil Consumidor (Visualizar/Editar) Visualizar/Atualizar dados pessoais (Nome, E-mail). Opções para: Alterar Senha, Gerenciar Geolocalização, Deletar Conta. | Botões de ação levam aos cadastros de atualização e Modais de confirmação sucesso/erro. |

---

## Fluxo Empreendedor (Telas 8, 9, 10, 11)

| Tela | Elementos Visuais e Foco | Navegação |
| :--- | :--- | :--- |
| **8** | Tela Inicial Boas Vindas Criar Perfil de Negócios Menu Simples: 1. "Criar Perfil do Negócio" ( Tela 9) icone de ? que abre llink landing page com tutoriais 2. “Gerenciar Perfil de Negócios”(tela10) 3."Visualizar Meu Anúncio"(Tela6-detalhes do negocio)❓" | 1. "Criar Perfil do Negócio" ( Tela 9) 2. “Gerenciar Perfil de Negócios”(tela10) 3."Visualizar Meu Anúncio"(Tela6-detalhes do negocio)❓" |
| **9** | Criação/Edição Perfil de Negócio Formulário Completo (Edição/Criação): Nome Fantasia, Descrição, Telefone, Endereço (com Geolocalização automática), Categoria, Horário. Campo de Upload de Foto. Campo Obrigatório: CNPJ/CPF (RNF03). Botão: "Salvar e Publicar". | Após salvar, retorna Modal de Sucesso/erro. segue para tela 8 |
| **10** | Painel de Gestão (Configurações do Perfil de Negocios) Opções de segurança e conta: Alterar Senha, atualizar cadastro pessoal -formulario cadastro/conta), atualizar perfil do negócio(formulario perfil de negocios), Excluir Perfil do Negócio (Isso é diferente de deletar a conta de usuário). excluir perfil de negocios e conta de usuario(deleta tudo) | Botões levam a Modais de confirmação de segurança e a formularios de gerenciamento. modais de sucesso/erro |
| **11** | - tela políticas de privacidade/lgpd | - |

---

## Adições Necessárias para Monetização e Encartes

### A. Para Anúncios de Destaque (Monetização na Tela 5)

Esta funcionalidade exige um novo Módulo de Gestão de Campanhas e uma alteração visual na tela de busca.

| Tela | Adição Necessária | Detalhamento |
| :--- | :--- | :--- |
| **Nova Tela (Módulo de Pagamento/Gestão)** | **Tela 8.1: Gestão de Destaques/Assinatura** | Um novo menu na Tela 8 (Inicial Empreendedor) deve levar a uma área onde o empreendedor: 1. Seleciona o pacote de destaque (Ex: 7 dias, 30 dias). 2. Realiza o pagamento (Integração com gateway de pagamento). |
| **Tela 5 (Busca - Home Consumidor)** | **Alteração Visual na Lista de Resultados** | Os Cards dos negócios que pagaram pelo destaque devem ser visualmente diferenciados (Ex: Borda colorida, Ícone "Destaque" ou posicionamento fixo no topo da lista/mapa, independentemente da distância). |
| **Sistema (Back-end)** | **Regra de Prioridade** | O sistema deve priorizar a exibição dos anúncios destacados (RBAC) nas primeiras posições da Tela 5, antes de aplicar o filtro de distância/geolocalização. |

### B. Para Encartes de Ofertas/Catálogo de Produtos (Expansão da Tela 9 e 6)

Esta funcionalidade exige novos campos de entrada para o empreendedor e um novo componente visual na tela do consumidor.

| Tela | Adição Necessária | Detalhamento |
| :--- | :--- | :--- |
| **Tela 9 (Criação/Edição Perfil de Negócio)** | **Novo Campo de Entrada (Upload/Link)** | Adicionar um campo opcional para o empreendedor: "Upload de Encarte/PDF" ou "Link para Catálogo de Ofertas Externo". |
| **Tela 6 (Detalhes do Negócio)** | **Novo Botão/Seção de Conteúdo** | Adicionar um novo Botão de Ação Grande na Tela 6 (abaixo dos botões "Ligar/WhatsApp" e "Traçar Rota") com o texto: "Ver Encarte de Ofertas" (RFxx). |
| **Navegação** | **Fluxo de Visualização do Encarte** | Este novo botão na Tela 6 deve abrir um Modal/Overlay para exibir o PDF/Imagem do encarte ou abrir o link do catálogo externo. |