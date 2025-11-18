| Fluxo | Telas Envolvidas | Descrição |
| :--- | :--- | :--- |
| **Fluxo 1: Acesso Inicial, Busca e Detalhes** | T1, T2, T3, T4 | Telas de Home/Busca, Cadastro, Login e Detalhes do Anúncio. |
| **Fluxo 2: Gestão de Conta e Anúncios (RBAC)** | T5, T6, T7, T8 | Telas de Perfil Pessoal, Menu de Gestão, Edição de Negócio e Painel de Gestão. |
| **Fluxo 3: Tela de Apoio e Regras de Segurança** | T9 | Tela de Termos e Políticas (LGPD). |

---

Total de Telas Únicas: T1, T2, T3, T4, T5, T6, T7, T8, T9.

O total é de **9 Telas**.

________________________________________________________________________________________

#### **TELA 1: Tela Inicial / Busca (Home)**
+----------------------------------------+
| [Localização Atual]   [Barra de Busca]|
|----------------------------------------|
| [Tags/Filtros: Promoções, Alimentação, |
|  Serviços, etc...]                     |
|----------------------------------------|
|        [ÁREA DO MAPA COM PINOS]        |
|----------------------------------------|
|                                        |
|  [CARD: Nome Negócio raio 1,5 km]       |
|  [DESCRIÇÃO CURTA]                     |
|----------------------------------------|
|                                        |
|  [HEADER: Criar Minha Conta (-> T2)]   |
|  [HEADER: Login (-> T3)]               |
+----------------------------------------+

#### **TELA 2: CADASTRO SIMPLES**
+----------------------------------------+
|                                        |
|  ←          Criar Minha Conta          |
|                                        |
|  Nome: ____________________________    |
|  CPF: _____________________________    |
|  Data de Nascimento: ______________    |
|  E-mail: __________________________    |
|  Senha: ___________________________    |
|  Contato WhatsApp: _______________     |
|                                        |
|  [ ] Aceito Termos e Políticas (T9)    |
|                                        |
|     +----------------------------+     |
|     |        Criar Conta         |     |
|     +----------------------------+     |
|                                        |
|     [Já tenho conta (Link -> T3)]      |
+----------------------------------------+

#### **TELA 3: LOGIN**
+----------------------------------------+
|                                        |
|  ←                Login                |
|                                        |
|  E-mail: __________________________    |
|  Senha: ___________________________    |
|                                        |
|     +----------------------------+     |
|     |          Entrar            |     |
|     +----------------------------+     |
|                                        |
|     [Criar Minha Conta (Link -> T2)]   |
+----------------------------------------+

#### **TELA 4: Detalhes do Negócio**
+----------------------------------------+
|                                        |
|  ←          [IMAGEM DO NEGÓCIO]         |
|                                        |
|  Nome do Negócio                       |
|  Descrição detalhada...                |
|                                        |
|  Endereço: Rua Exemplo, 123            |
|  Horário: Seg-Sex 09h-18h              |
|     +----------------------------+     |
|     |     Ligar / WhatsApp       |     |
|     +----------------------------+     |
|     +----------------------------+     |
|     |       Traçar Rota           |     |
|     +----------------------------+     |
|                                        |
|  [Botão Favoritar]                     |
+----------------------------------------+

#### **TELA 5: PERFIL PESSOAL (CRUD Pessoal)**
+----------------------------------------+
|                                        |
|  ←          Meu Perfil Pessoal         |
|                                        |
|  Nome: [Campo Editável]                |
|  E-mail: [Campo Editável]              |
|  CPF: [Somente Visualização]           |
|                                        |
|  +---------------------------------+   |
|  |       Alterar Senha             |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |       Excluir Conta             |   |
|  +---------------------------------+   |
|                                        |
+----------------------------------------+

#### **TELA 6: MENU DE GESTÃO (Empreendedor/Anunciante)**
+----------------------------------------+
|                                        |
|  ←          Menu do Anunciante        |
|                                        |
|  +---------------------------------+   |
|  |  1. Gerenciar Perfil Pessoal     |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |  2. Gerenciar Negócio (Anúncio) |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |  3. Criar Novo Anúncio           |   |
|  +---------------------------------+   |
|                                        |
+----------------------------------------+

#### **TELA 7: Criação/Edição de Negócio (CRUD Anúncio)**
+----------------------------------------+
|                                        |
|  ←    Perfil do Meu Negócio (CRUD)     |
|                                        |
|  Nome Fantasia: ___________________    |
|  Descrição: _______________________    |
|  Telefone: ________________________    |
|  Endereço: ________________________    |
|  (Geolocalização Automática)           |
|  Categoria: [Dropdown]                 |
|  CNPJ/CPF: ________________________    |
|  [UPLOAD DE FOTO AQUI]                 |
|                                        |
|     +----------------------------+     |
|     |    Salvar e Publicar       |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+

#### **TELA 8: PAINEL DE GESTÃO (CRUD Anúncio)**
+----------------------------------------+
|                                        |
|  ←     Painel de Gestão (Anúncio)       |
|                                        |
|  [Visualização Rápida: Nome, Categoria]|
|                                        |
|  +---------------------------------+   |
|  |        Visualizar Anúncio       |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |          Editar Anúncio         |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |        Excluir Anúncio          |   |
|  +---------------------------------+   |
|                                        |
+----------------------------------------+

#### **TELA 9: Termos e Políticas (LGPD)**
+----------------------------------------+
|                                        |
|  ←    Políticas de Privacidade (LGPD)   |
|                                        |
|  [Aqui estará o texto completo sobre   |
|   termos de uso e privacidade, com     |
|   scroll se necessário. Usado para:    |
|   1. Aceite no Cadastro (T2)           |
|   2. Documentação para Exclusão (T5)]  |
|  ...................................   |
|                                        |
|     +----------------------------+     |
|     |           Fechar           |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+
