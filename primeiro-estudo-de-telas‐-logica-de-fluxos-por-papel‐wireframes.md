# 1. Wireframes do Protótipo (Fase 1 - MVP)

## 1.1. Fluxo Comum (Telas 1, 2, 3, 4)

#### **Tela 1: Tela Inicial (Boas-Vindas)**
```markdown
+----------------------------------------+
|                                        |
|                [LOGO ACHOU!]           |
|                                        |
|           Seja Bem-vindo ao ACHOU!     |
|                                        |
|                                        |
|     +----------------------------+     |
|     |     Criar Minha Conta      |     |
|     +----------------------------+     |
|                                        |
|     +----------------------------+     |
|     |   Já Tenho Conta (Login)   |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+

### Tela 2: Cadastro (Início) - Escolha do Papel
+----------------------------------------+
|                                        |
|    Qual o seu objetivo com o ACHOU!?   |
|                                        |
|                                        |
|     +----------------------------+     |
|     |  Sou Consumidor            |     |
|     |  (Quero Buscar Negócios)   |     |
|     +----------------------------+     |
|                                        |
|     +----------------------------+     |
|     |  Sou Empreendedor          |     |
|     |  (Quero Anunciar)          |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+

###Tela 3: Cadastro (Finalização)

+----------------------------------------+
|                                        |
|             Criar Minha Conta          |
|                                        |
|  Nome: ____________________________    |
|  CPF: _____________________________    |
|  Data de Nascimento: ______________    |
|  Endereço: ________________________    |
|  E-mail: __________________________    |
|  Senha: ___________________________    |
|  Confirmar Senha: _________________    |
|  Contato WhatsApp: _______________     |
|                                        |
|  [ ] Aceito/Declaro que li e concordo  |
|      (tela 11 LGPD)                    |
|                                        |
|     +----------------------------+     |
|     |        Criar Conta         |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+

###Tela 4: Login (Direcionamento)

+----------------------------------------+
|                                        |
|                 Login                  |
|                                        |
|  E-mail: __________________________    |
|  Senha: ___________________________    |
|                                        |
|     +----------------------------+     |
|     |          Entrar            |     |
|     +----------------------------+     |
|                                        |
|     +----------------------------+     |
|     |    Entrar com Google       |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+

##1.2. Fluxo Consumidor (Telas 5, 6, 7)

###Tela 5: Tela de Busca (Home - Consumidor)

+----------------------------------------+
| [Localização Atual]   [Barra de Busca]|
|----------------------------------------|
| [Tags/Filtros: Promoções, Alimentação, |
|  Serviços, etc...]                     |
|----------------------------------------|
|        [ÁREA DO MAPA COM PINOS]        |
|----------------------------------------|
|                                        |
|  [CARD: Nome Negócio raio 1,5 km]       |
|  [DESCRIÇÃO CURTA]                     |
|----------------------------------------|
|  [CARD: Nome Negócio 2 - 2.1 km]       |
|  [DESCRIÇÃO CURTA]                     |
|----------------------------------------|
|  (Scroll para mais resultados)         |
+----------------------------------------+

### Tela 6: Detalhes do Negócio 

+----------------------------------------+
|                                        |
|          [IMAGEM DO NEGÓCIO]           |
|                                        |
|  Nome do Negócio                       |
|  Descrição detalhada do negócio...     |
|                                        |
|  Endereço: Rua Exemplo, 123            |
|  Horário: Seg-Sex 09h-18h              |
|  Categoria: Alimentação                |
|  Distância: 1.5 km                     |
|                                        |
|     +----------------------------+     |
|     |     Ligar / WhatsApp (RF08)|     |
|     +----------------------------+     |
|                                        |
|     +----------------------------+     |
|     |       Traçar Rota (RF07)   |     |
|     +----------------------------+     |
|                                        |
|  Botão KPI: "Este Catálogo Foi Útil?"  |
|  [Sim] [Não]                           |
|                                        |
+----------------------------------------+


###Tela 7: Perfil Consumidor (Visualizar/Editar)

+----------------------------------------+
|                                        |
|             Meu Perfil                 |
|                                        |
|  Nome: [Nome do Usuário]               |
|  E-mail: [email@exemplo.com]           |
|                                        |
|  +---------------------------------+   |
|  |       Alterar Senha             |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |   Gerenciar Geolocalização      |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |         Deletar Conta           |   |
|  +---------------------------------+   |
|                                        |
+----------------------------------------+

##1.3. Fluxo Empreendedor (Telas 8, 9, 10, 11)

###Tela 8: Tela Inicial (Empreendedor) 

+----------------------------------------+
|                                        |
|      Bem-vindo, [Nome Empreendedor]!   |
|                                        |
|     +----------------------------+     |
|     | 1. Criar Perfil do Negócio | (-> T9)
|     +----------------------------+     |
|                                        |
|     +----------------------------+     |
|     | 2. Gerenciar Perfil de Negócios| (-> T10)
|     +----------------------------+     |
|                                        |
|     +----------------------------+     |
|     | 3. Visualizar Meu Anúncio  | (-> T6)
|     +----------------------------+     |
|                                        |
|  [Ícone ?] -> Link para Tutoriais       |
|                                        |
+----------------------------------------+

### Tela 9: Criação/Edição Perfil de Negócio 

+----------------------------------------+
|                                        |
|       Perfil do Meu Negócio            |
|                                        |
|  Nome Fantasia: ___________________    |
|  Descrição: _______________________    |
|             _______________________    |
|  Telefone: ________________________    |
|  Endereço: ________________________    |
|  (Geolocalização Automática)           |
|  Categoria: [Dropdown de Categorias]   |
|  Horário de Funcionamento: ________    |
|  CNPJ/CPF: ________________________    |
|                                        |
|  [UPLOAD DE FOTO AQUI]                 |
|                                        |
|     +----------------------------+     |
|     |    Salvar e Publicar       |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+

###Tela 10: Painel de Gestão (Configurações do Perfil de Negócios)

+----------------------------------------+
|                                        |
|       Painel de Gestão                 |
|                                        |
|  +---------------------------------+   |
|  |         Alterar Senha           |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |   Atualizar Cadastro Pessoal    |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |  Atualizar Perfil do Negócio    |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |  Excluir Perfil do Negócio      |   |
|  +---------------------------------+   |
|                                        |
|  +---------------------------------+   |
|  |  Excluir Perfil de Negócios     |   |
|  |  e Conta de Usuário (tudo)      |   |
|  +---------------------------------+   |
|                                        |
+----------------------------------------+

###  Tela 11: Políticas de Privacidade/LGPD

+----------------------------------------+
|                                        |
|     Políticas de Privacidade (LGPD)     |
|                                        |
|  [Aqui estará o texto completo sobre   |
|   políticas de privacidade e termos    |
|   de uso, com scroll se necessário.]   |
|                                        |
|  ...................................   |
|  ...................................   |
|  ...................................   |
|                                        |
|     +----------------------------+     |
|     |           Fechar           |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+



