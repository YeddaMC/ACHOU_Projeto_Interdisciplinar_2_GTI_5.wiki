# **Como usei **

Todos os diagramas UML do projeto (Casos de Uso, Sequência e Classes) foram modelados em arquivos PlantUML (`.puml`) e renderizados usando o servidor público do PlantUML.

- Servidor usado: https://www.plantuml.com/plantuml/uml

Fluxo rápido para reproduzir/visualizar:

1. Abra um renderizador online como `https://www.planttext.com/` (recomendado) ou use a extensão PlantUML no VS Code.
2. Copie/cole o conteúdo do arquivo `.puml` (por exemplo `usecases.puml`) no editor da página.
3. Clique em submit e o editor renderiza automaticamente; escolha PNG/SVG para baixar ou incorporar. Ou ASCII para renderizar em mkd.


-- fim --

**Diagramas presentes nesta pagina:**


- ` 1. usecases.puml` — diagrama de casos de uso (resumo principal).
- ` 2. DiagramaCasosDeUso_Estruturado_ACHOU.puml` — versão estruturada do diagrama de casos de uso.
- ` 3. Sequencia_BuscarVisualizarNegocios_CORRIGIDO.puml` — sequência: buscar e visualizar negócios (CU04/CU05).
- ` 4. Sequencia_GerenciarContaPessoal_CORRIGIDO.puml` — sequência: cadastro e login (CU01/CU02).
- ` 5. Sequencia_GerenciarPerfilNegocio.puml` — sequência: gerenciar perfil de negócio (CU07).
- ` 6. Sequencia_FavoritarNegocios.puml` — sequência: favoritar/desfavoritar negócios.

- ` 7. Sequencia_ConversaoContato.puml` — sequência: conversão e redirecionamento para contato (CU06).
- ` 8. DiagramaDeClasses_ACHOU.puml` — diagrama de classes do sistema.


________________________________________________________________________________________________________________________________________________________

# **1. Casos De Uso**

@startuml
' Diagrama de Casos de Uso - Protótipo ACHOU!
' Versão: 2025-11-23
' Autor: equipe ACHOU

left to right direction

actor "Usuário (Cliente)" as User
actor "Anunciante" as Seller
actor "Administrador" as Admin

rectangle "Sistema ACHOU" {
  User -- (Buscar negócios)
  User -- (Visualizar detalhes de anúncio)
  User -- (Favoritar anúncio)
  User -- (Criar conta)
  User -- (Login)
  User -- (Entrar em contato: ligar/WhatsApp)

  Seller -- (Criar/Editar anúncio)
  Seller -- (Gerenciar anúncio)
  

  Admin -- (Gerenciar usuários)
  Admin -- (Revisar conteúdo reportado)
}

(Buscar negócios) .u.> (Visualizar detalhes de anúncio) : "seleciona"
(Criar conta) .u.> (Login) : "após registro"
(Criar/Editar anúncio) --> (Gerenciar anúncio) : "atualiza dados"

note right of User
  Observações:
  - Ações sensíveis (favoritar, criar/editar, excluir) exigem autenticação.
  - Exclusão de conta passa por confirmação explícita (LGPD).
end note

@enduml

__________________________________________________________________________________________________________________________--
# 2.Diagrama Casos De Uso Estruturados

@startuml DiagramaCasosDeUso_Estruturado_ACHOU

left to right direction

' Definição clara dos atores
actor "Usuário Geral" as UsuarioGeral
actor "Consumidor" as Consumidor
actor "Empreendedor" as Empreendedor

' Generalizações (herança de comportamento)
UsuarioGeral <|-- Consumidor
UsuarioGeral <|-- Empreendedor

rectangle "Sistema ACHOU!" {
  usecase "Cadastrar Usuário" as CU01
  usecase "Autenticar (Login)" as CU02
  usecase "Gerenciar Perfil Pessoal" as CU03
  usecase "Buscar Comércio Local" as CU04
  usecase "Acessar Detalhes do Negócio" as CU05
  usecase "Iniciar Contato" as CU06
  usecase "Gerenciar Publicação do Negócio" as CU07
  usecase "Publicar Oferta/Destaque" as CUExt

  ' Relação de INCLUSÃO
  CU03 ..> CU02 : <<include>>
  CU07 ..> CU02 : <<include>>
  
  ' Relação de EXTENSÃO
  CUExt .> CU07 : <<extend>>
}

' Atores Secundários
actor "Sistema Geolocalização" as Geo
actor "WhatsApp" as WA

' Associações de Casos de Uso (COM SIGLAS)
UsuarioGeral -- CU01 : CU01
UsuarioGeral -- CU02 : CU02
UsuarioGeral -- CU03 : CU03

Consumidor -- CU04 : CU04
Consumidor -- CU05 : CU05
Consumidor -- CU06 : CU06

Empreendedor -- CU07 : CU07

Geo -- CU04 : CU04
WA -- CU06 : CU06

@enduml
_____________________________________________________________________________________________________________________________________
     ┌─────────────┐                                                                                  
                                                                       │Usuário Geral│                                                                                  
                                                                       ├─────────────┤                                                                                  
                                                                       └─────────────┘                                                                                  
                                                                              |                                                                                         
                                                                              |                                                                                         
                                           ┌─────────────────┐         ┌────────────┐        ┌──────────────────────┐      ┌──────────┐                   ┌────────┐    
                                           │Cadastrar Usuário│         │Empreendedor│        │Sistema Geolocalização│      │Consumidor│                   │WhatsApp│    
                                           ├─────────────────┤         ├────────────┤        ├──────────────────────┤      ├──────────┤                   ├────────┤    
                                           └─────────────────┘         └────────────┘        └──────────────────────┘      └──────────┘                   └────────┘    
                                                                                                         |                                                     |        
┌────────────────────────┐  ┌────────────────────────┐   ┌───────────────────────────────┐   ┌─────────────────────┐   ┌───────────────────────────┐   ┌───────────────┐
│Gerenciar Perfil Pessoal│  │Publicar Oferta/Destaque│   │Gerenciar Publicação do Negócio│   │Buscar Comércio Local│   │Acessar Detalhes do Negócio│   │Iniciar Contato│
├────────────────────────┤  ├────────────────────────┤---├───────────────────────────────┤   ├─────────────────────┤   ├───────────────────────────┤   ├───────────────┤
└────────────────────────┘  └────────────────────────┘   └───────────────────────────────┘   └─────────────────────┘   └───────────────────────────┘   └───────────────┘
                                                                          |                                                                                             
                                                                                                                                                                        
                                                                ┌──────────────────┐                                                                                    
                                                                │Autenticar (Login)│                                                                                    
                                                                ├──────────────────┤                                                                                    
                                                                └──────────────────┘                                          


_________________________________________________________________________________________________________________________

# 3. Buscar Visualizar

@startuml
title 5.4 – Buscar e Visualizar Negócios (CU04 e CU05)

actor "Consumidor" as Consumidor
boundary "App ACHOU! UI" as UI
control "Módulo GPS/Localização" as GPS
control "API de Busca (Backend)" as API
database "DB Negócios" as DB

/' ==================================
   FLUXO PRINCIPAL – BUSCAR COMÉRCIO LOCAL (CU04)
   ================================== '/
Consumidor -> UI : 1. Acessa Tela Inicial / Busca
UI -> GPS : 2. getLocalizacaoAtual()

alt Localização obtida com sucesso
    GPS --> UI : 3. coordenadas(lat, lon)
    UI -> API : 4. buscarNegocios(lat, lon, filtros)
    note right of API
        Aplica raio de proximidade e filtros de categoria (Conforme RNF-02)
    end note
    API -> DB : 5. consultaNegociosProximos(lat, lon)
    DB --> API : 6. retornarLista(resultados)
    API -> UI : 7. enviarLista(resultados)
    UI -> Consumidor : 8. exibirListaEMapa(resultados)
else Falha na localização
    GPS --> UI : 3.1. erroLocalizacao()
    UI -> Consumidor : 8.1. exibirMensagem("Localização indisponível")
end

/' ==================================
   FLUXO SECUNDÁRIO – VISUALIZAR DETALHES DO NEGÓCIO (CU05)
   ================================== '/
group Visualizar Detalhes do Negócio (CU05)
    Consumidor -> UI : 9. selecionarNegocio(ID_Negocio)
    UI -> API : 10. getDetalhes(ID_Negocio)
    API -> DB : 11. buscarDetalhesCompletos(ID_Negocio)
    DB --> API : 12. retornarDetalhes()
    API -> UI : 13. enviarDetalhesComContato(dados)
    UI -> Consumidor : 14. exibirTelaDeDetalhes(dados)
end

@enduml
______________________________________________________________________________________________________________________________________________

  5.4 - Buscar e Visualizar Negócios (CU04 e CU05)                                                                                 
                                                                                                                                                                                                                           
                         ┌─┐                                                                                                                                                      ,.-^^-._                                 
                         ║"│                                                                                                                                                     |-.____.-|                                
                         └┬┘                                                                                                                                                     |        |                                
                         ┌┼┐                                            |   ,-.                                                                                                  |        |                                
                          │                                             +--{   )             ┌──────────────────────┐           ┌──────────────────────┐                         |        |                                
                         ┌┴┐                                            |   `-'              │Módulo GPS/Localização│           │API de Busca (Backend)│                         '-.____.-'                                
                     Consumidor                                      App ACHOU! UI           └──────────────────────┘           └──────────────────────┘                        DB Negócios                                
                          │        1. Acessa Tela Inicial / Busca          │                             │                                  │                                        │                                     
                          │───────────────────────────────────────────────>│                             │                                  │                                        │                                     
                          │                                                │                             │                                  │                                        │                                     
                          │                                                │  2. getLocalizacaoAtual()   │                                  │                                        │                                     
                          │                                                │────────────────────────────>│                                  │                                        │                                     
                          │                                                │                             │                                  │                                        │                                     
                          │                                                │                             │                                  │                                        │                                     
          ╔══════╤════════╪════════════════════════════════════════════════╪═════════════════════════════╪══════════════════════════════════╪════════════════════════════════════════╪════════════════════════════════════╗
          ║ ALT  │  Localização obtida com sucesso                         │                             │                                  │                                        │                                    ║
          ╟──────┘        │                                                │                             │                                  │                                        │                                    ║
          ║               │                                                │  3. coordenadas(lat, lon)   │                                  │                                        │                                    ║
          ║               │                                                │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │                                  │                                        │                                    ║
          ║               │                                                │                             │                                  │                                        │                                    ║
          ║               │                                                │             4. buscarNegocios(lat, lon, filtros)               │                                        │                                    ║
          ║               │                                                │───────────────────────────────────────────────────────────────>│                                        │                                    ║
          ║               │                                                │                             │                                  │                                        │                                    ║
          ║               │                                                │                             │                                  │ ╔══════════════════════════════════════╧══════════════════════════════╗     ║
          ║               │                                                │                             │                                  │ ║Aplica raio de proximidade e filtros de categoria (Conforme RNF-02) ░║     ║
          ║               │                                                │                             │                                  │ ╚══════════════════════════════════════╤══════════════════════════════╝     ║
          ║               │                                                │                             │                                  │ 5. consultaNegociosProximos(lat, lon)  │                                    ║
          ║               │                                                │                             │                                  │───────────────────────────────────────>│                                    ║
          ║               │                                                │                             │                                  │                                        │                                    ║
          ║               │                                                │                             │                                  │     6. retornarLista(resultados)       │                                    ║
          ║               │                                                │                             │                                  │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                                    ║
          ║               │                                                │                             │                                  │                                        │                                    ║
          ║               │                                                │                  7. enviarLista(resultados)                    │                                        │                                    ║
          ║               │                                                │<───────────────────────────────────────────────────────────────│                                        │                                    ║
          ║               │                                                │                             │                                  │                                        │                                    ║
          ║               │        8. exibirListaEMapa(resultados)         │                             │                                  │                                        │                                    ║
          ║               │<───────────────────────────────────────────────│                             │                                  │                                        │                                    ║
          ╠═══════════════╪════════════════════════════════════════════════╪═════════════════════════════╪══════════════════════════════════╪════════════════════════════════════════╪════════════════════════════════════╣
          ║ [Falha na localização]                                         │                             │                                  │                                        │                                    ║
          ║               │                                                │   3.1. erroLocalizacao()    │                                  │                                        │                                    ║
          ║               │                                                │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │                                  │                                        │                                    ║
          ║               │                                                │                             │                                  │                                        │                                    ║
          ║               │8.1. exibirMensagem("Localização indisponível") │                             │                                  │                                        │                                    ║
          ║               │<───────────────────────────────────────────────│                             │                                  │                                        │                                    ║
          ╚═══════════════╪════════════════════════════════════════════════╪═════════════════════════════╪══════════════════════════════════╪════════════════════════════════════════╪════════════════════════════════════╝
                          │                                                │                             │                                  │                                        │                                     
                          │                                                │                             │                                  │                                        │                                     
          ╔═══════════════╪════════════════════════╤═══════════════════════╪═════════════════════════════╪══════════════════════════════════╪════════════════════════════════════════╪═══════════════╗                     
          ║ VISUALIZAR DETALHES DO NEGÓCIO (CU05)  │                       │                             │                                  │                                        │               ║                     
          ╟───────────────────────9. selecionarNegocio(ID_Negocio)         │                             │                                  │                                        │               ║                     
          ║               │───────────────────────────────────────────────>│                             │                                  │                                        │               ║                     
          ║               │                                                │                             │                                  │                                        │               ║                     
          ║               │                                                │                  10. getDetalhes(ID_Negocio)                   │                                        │               ║                     
          ║               │                                                │───────────────────────────────────────────────────────────────>│                                        │               ║                     
          ║               │                                                │                             │                                  │                                        │               ║                     
          ║               │                                                │                             │                                  │11. buscarDetalhesCompletos(ID_Negocio) │               ║                     
          ║               │                                                │                             │                                  │───────────────────────────────────────>│               ║                     
          ║               │                                                │                             │                                  │                                        │               ║                     
          ║               │                                                │                             │                                  │        12. retornarDetalhes()          │               ║                     
          ║               │                                                │                             │                                  │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│               ║                     
          ║               │                                                │                             │                                  │                                        │               ║                     
          ║               │                                                │              13. enviarDetalhesComContato(dados)               │                                        │               ║                     
          ║               │                                                │<───────────────────────────────────────────────────────────────│                                        │               ║                     
          ║               │                                                │                             │                                  │                                        │               ║                     
          ║               │        14. exibirTelaDeDetalhes(dados)         │                             │                                  │                                        │               ║                     
          ║               │<───────────────────────────────────────────────│                             │                                  │                                        │               ║                     
          ╚═══════════════╪════════════════════════════════════════════════╪═════════════════════════════╪══════════════════════════════════╪════════════════════════════════════════╪═══════════════╝                     
                     Consumidor                                      App ACHOU! UI           ┌──────────────────────┐           ┌──────────────────────┐                        DB Negócios                                
                         ┌─┐                                            |   ,-.              │Módulo GPS/Localização│           │API de Busca (Backend)│                          ,.-^^-._                                 
                         ║"│                                            +--{   )             └──────────────────────┘           └──────────────────────┘                         |-.____.-|                                
                         └┬┘                                            |   `-'                                                                                                  |        |                                
                         ┌┼┐                                                                                                                                                     |        |                                
                          │                                                                                                                                                      |        |                                
                         ┌┴┐                                                                                                                                                     '-.____.-'                                


____________________________________________________________________________________________________

# 4. Contato

@startuml Sequencia_ConversaoContato

title 5.5 - Conversão e Contato (CU06)

actor Consumidor
boundary "App ACHOU! UI" as UI
control "Sistema Operacional (SO)" as SO
control "App de Comunicação" as WA

' Fluxo: Iniciar Contato (Redirecionamento)
Consumidor -> UI : 1. clicaIniciarContato() (CU06)
note right of UI
  Acessa o link de contato do Empreendedor 
  (obtido no CU05)
end note

UI -> SO : 2. abrirURI(link_whatsapp)

alt Link Válido
  SO -> WA : 3. iniciaDeepLink()
  WA -> Consumidor : 4. exibeConversaComEmpreendedor()
  note over Consumidor, WA
    Fluxo do ACHOU! encerrado.
    Comunicação segue no app externo.
  end note
else Link Inválido ou Erro
  SO --> UI : 3.1. erroAbrirURI()
  UI -> Consumidor : 4.1. exibirErro("Contato indisponível ou link inválido")
end

@enduml



 5.5 - Conversão e Contato (CU06)                                                                
                                                                                                                                                                          
                         ┌─┐                                                                                                                                              
                         ║"│                                                                                                                                              
                         └┬┘                                                                                                                                              
                         ┌┼┐                                                     |   ,-.                                                                                  
                          │                                                      +--{   )             ┌────────────────────────┐           ┌──────────────────┐           
                         ┌┴┐                                                     |   `-'              │Sistema Operacional (SO)│           │App de Comunicação│           
                     Consumidor                                               App ACHOU! UI           └────────────────────────┘           └──────────────────┘           
                          │            1. clicaIniciarContato() (CU06)              │                              │                                 │                    
                          │────────────────────────────────────────────────────────>│                              │                                 │                    
                          │                                                         │                              │                                 │                    
                          │                                                         │ ╔════════════════════════════╧══════════════╗                  │                    
                          │                                                         │ ║Acessa o link de contato do Empreendedor  ░║                  │                    
                          │                                                         │ ║(obtido no CU05)                           ║                  │                    
                          │                                                         │ ╚════════════════════════════╤══════════════╝                  │                    
                          │                                                         │ 2. abrirURI(link_whatsapp)   │                                 │                    
                          │                                                         │─────────────────────────────>│                                 │                    
                          │                                                         │                              │                                 │                    
                          │                                                         │                              │                                 │                    
          ╔══════╤════════╪═════════════════════════════════════════════════════════╪══════════════════════════════╪═════════════════════════════════╪═══════════════════╗
          ║ ALT  │  Link Válido                                                     │                              │                                 │                   ║
          ╟──────┘        │                                                         │                              │                                 │                   ║
          ║               │                                                         │                              │      3. iniciaDeepLink()        │                   ║
          ║               │                                                         │                              │────────────────────────────────>│                   ║
          ║               │                                                         │                              │                                 │                   ║
          ║               │                                            4. exibeConversaComEmpreendedor()           │                                 │                   ║
          ║               │<─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────│                   ║
          ║               │                                                         │                              │                                 │                   ║
          ║      ╔════════╧═════════════════════════════════════════════════════════╧══════════════════════════════╧═════════════════════════════════╧════════╗          ║
          ║      ║Fluxo do ACHOU! encerrado.                                                                                                                 ░║          ║
          ║      ║Comunicação segue no app externo.                                                                                                           ║          ║
          ╠══════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════════╣
          ║ [Link Inválido ou Erro]                                                 │                              │                                 │                   ║
          ║               │                                                         │     3.1. erroAbrirURI()      │                                 │                   ║
          ║               │                                                         │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                                 │                   ║
          ║               │                                                         │                              │                                 │                   ║
          ║               │4.1. exibirErro("Contato indisponível ou link inválido") │                              │                                 │                   ║
          ║               │<────────────────────────────────────────────────────────│                              │                                 │                   ║
          ╚═══════════════╪═════════════════════════════════════════════════════════╪══════════════════════════════╪═════════════════════════════════╪═══════════════════╝
                     Consumidor                                               App ACHOU! UI           ┌────────────────────────┐           ┌──────────────────┐           
                         ┌─┐                                                     |   ,-.              │Sistema Operacional (SO)│           │App de Comunicação│           
                         ║"│                                                     +--{   )             └────────────────────────┘           └──────────────────┘           
                         └┬┘                                                     |   `-'                                                                                  
                         ┌┼┐                                                                                                                                              
                          │                                                                                                                                               
                         ┌┴┐                                                                                                           

___________________________________________________________________________________________________________________________________

# Gerenciar Conta Pessoal

@startuml Sequencia_GerenciarContaPessoal_CORRIGIDO

title 5.1 – Gerenciar Conta de Usuário Pessoal (Cadastro e Login)

actor "Usuário (Empreendedor/Consumidor)" as Ator
boundary "App ACHOU! UI" as UI
control "API de Autenticação (Backend)" as API
database "DB Usuários" as DB

' ==============================
' 1. FLUXO DE CADASTRO (CU01)
' ==============================
Ator -> UI : 1. Inicia Cadastro
UI -> API : 2. postCredenciais(email, senha, tipo)
note right of API
  Valida formato e unicidade de e-mail
end note
API -> DB : 3. salvarNovoUsuario(dados)
DB --> API : 4. sucesso()
API -> UI : 5. exibirMensagem("Cadastro concluído com sucesso")

' ==============================
' 2. FLUXO DE LOGIN (CU02)
' ==============================
group Fluxo de Autenticação (CU02 - include obrigatório)
  Ator -> UI : 6. solicitaLogin(email, senha)
  UI -> API : 7. autenticar(email, senha)
  API -> DB : 8. buscarCredenciais(email)
  DB --> API : 9. retornarDados()

  alt Senha válida
    API -> UI : 10. sucessoLogin(token)
    UI -> Ator : 11. exibirTelaInicial()
  else Senha inválida
    API -> UI : 10.1. erroAutenticacao("Credenciais incorretas")
  end
end
@enduml
_________________________________________________________________________
  5.1 - Gerenciar Conta de Usuário Pessoal (Cadastro e Login)                                                          
                                                                                                                                                                                        
                                              ┌─┐                                                                                                                   ,.-^^-._            
                                              ║"│                                                                                                                  |-.____.-|           
                                              └┬┘                                                                                                                  |        |           
                                              ┌┼┐                              |   ,-.                                                                             |        |           
                                               │                               +--{   )                                 ┌─────────────────────────────┐            |        |           
                                              ┌┴┐                              |   `-'                                  │API de Autenticação (Backend)│            '-.____.-'           
                               Usuário (Empreendedor/Consumidor)            App ACHOU! UI                               └─────────────────────────────┘           DB Usuários           
                                               │       1. Inicia Cadastro         │                                                    │                               │                
                                               │─────────────────────────────────>│                                                    │                               │                
                                               │                                  │                                                    │                               │                
                                               │                                  │      2. postCredenciais(email, senha, tipo)        │                               │                
                                               │                                  │───────────────────────────────────────────────────>│                               │                
                                               │                                  │                                                    │                               │                
                                               │                                  │                                                    │ ╔═════════════════════════════╧════════╗       
                                               │                                  │                                                    │ ║Valida formato e unicidade de e-mail ░║       
                                               │                                  │                                                    │ ╚═════════════════════════════╤════════╝       
                                               │                                  │                                                    │ 3. salvarNovoUsuario(dados)   │                
                                               │                                  │                                                    │──────────────────────────────>│                
                                               │                                  │                                                    │                               │                
                                               │                                  │                                                    │         4. sucesso()          │                
                                               │                                  │                                                    │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │                
                                               │                                  │                                                    │                               │                
                                               │                                  │5. exibirMensagem("Cadastro concluído com sucesso") │                               │                
                                               │                                  │<───────────────────────────────────────────────────│                               │                
                                               │                                  │                                                    │                               │                
                                               │                                  │                                                    │                               │                
          ╔════════════════════════════════════╪════════════════╤═════════════════╪════════════════════════════════════════════════════╪═══════════════════════════════╪═══════════════╗
          ║ FLUXO DE AUTENTICAÇÃO (CU02 - INCLUDE OBRIGATÓRIO)  │                 │                                                    │                               │               ║
          ╟──────────────────────────────────────6. solicitaLogin(email, senha)   │                                                    │                               │               ║
          ║                                    │─────────────────────────────────>│                                                    │                               │               ║
          ║                                    │                                  │                                                    │                               │               ║
          ║                                    │                                  │            7. autenticar(email, senha)             │                               │               ║
          ║                                    │                                  │───────────────────────────────────────────────────>│                               │               ║
          ║                                    │                                  │                                                    │                               │               ║
          ║                                    │                                  │                                                    │ 8. buscarCredenciais(email)   │               ║
          ║                                    │                                  │                                                    │──────────────────────────────>│               ║
          ║                                    │                                  │                                                    │                               │               ║
          ║                                    │                                  │                                                    │      9. retornarDados()       │               ║
          ║                                    │                                  │                                                    │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │               ║
          ║                                    │                                  │                                                    │                               │               ║
          ║                                    │                                  │                                                    │                               │               ║
          ║         ╔══════╤═══════════════════╪══════════════════════════════════╪════════════════════════════════════════════════════╪════════════════════════╗      │               ║
          ║         ║ ALT  │  Senha válida     │                                  │                                                    │                        ║      │               ║
          ║         ╟──────┘                   │                                  │                                                    │                        ║      │               ║
          ║         ║                          │                                  │              10. sucessoLogin(token)               │                        ║      │               ║
          ║         ║                          │                                  │<───────────────────────────────────────────────────│                        ║      │               ║
          ║         ║                          │                                  │                                                    │                        ║      │               ║
          ║         ║                          │     11. exibirTelaInicial()      │                                                    │                        ║      │               ║
          ║         ║                          │<─────────────────────────────────│                                                    │                        ║      │               ║
          ║         ╠══════════════════════════╪══════════════════════════════════╪════════════════════════════════════════════════════╪════════════════════════╣      │               ║
          ║         ║ [Senha inválida]         │                                  │                                                    │                        ║      │               ║
          ║         ║                          │                                  │ 10.1. erroAutenticacao("Credenciais incorretas")   │                        ║      │               ║
          ║         ║                          │                                  │<───────────────────────────────────────────────────│                        ║      │               ║
          ║         ╚══════════════════════════╪══════════════════════════════════╪════════════════════════════════════════════════════╪════════════════════════╝      │               ║
          ╚════════════════════════════════════╪══════════════════════════════════╪════════════════════════════════════════════════════╪═══════════════════════════════╪═══════════════╝
                               Usuário (Empreendedor/Consumidor)            App ACHOU! UI                               ┌─────────────────────────────┐           DB Usuários           
                                              ┌─┐                              |   ,-.                                  │API de Autenticação (Backend)│             ,.-^^-._            
                                              ║"│                              +--{   )                                 └─────────────────────────────┘            |-.____.-|           
                                              └┬┘                              |   `-'                                                                             |        |           
                                              ┌┼┐                                                                                                                  |        |           
                                               │                                                                                                                   |        |           
                                              ┌┴┐                                                                                                                  '-.____.-'    
_________________________________________________________________________


# 5. Gerenciar Perfil de Negócio

@startuml Sequencia_GerenciarPerfilNegocio

title 5.2 - Gerenciar Perfil de Negócio (CU07)

actor Empreendedor
boundary "App ACHOU! UI" as UI
control "API Cadastro/Perfil (Backend)" as API
control "Módulo Geolocalização" as Geo
database "DB Perfis" as DB

' Fluxo: Empreendedor edita dados, incluindo endereço e possível Oferta (CUExt)
Empreendedor -> UI : 1. Acessa Gerenciar Perfil (CU07)
UI -> API : 2. getDadosNegocio(ID)
API -> DB : 3. buscarDados(ID)
DB --> API : 4. retornarDados()
API -> UI : 5. exibirFormulario(dados)

Empreendedor -> UI : 6. editaDados(nome, descricao, **endereco**)

' Fluxo Opcional de Extensão (CUExt)
group <<extend>> Publicar Oferta/Destaque (CUExt)
  Empreendedor -> UI : 7. ativaOpcaoOferta(dadosOferta)
  UI -> API : 8. validaDadosOferta()
end

UI -> API : 9. salvarAlteracoes(dados)

API -> Geo : 10. geolocalizar(endereco)

alt Endereço Válido
  Geo --> API : 11. coordenadas(lat, lon)
  API -> DB : 12. atualizarPerfil(dados, lat, lon)
  DB --> API : 13. sucesso()
  API -> UI : 14. exibirMensagem("Perfil atualizado")
else Endereço Inválido
  Geo --> API : 11.1. erroGeolocalizacao()
  API -> UI : 14.1. exibirErro("Endereço inválido. Corrija.")
end

@enduml
___________________________________________________________________________________________________________
5.2 - Gerenciar Perfil de Negócio (CU07)                                                                            
                                                                                                                                                                                                          
                          ┌─┐                                                                                                                                                          ,.-^^-._           
                          ║"│                                                                                                                                                         |-.____.-|          
                          └┬┘                                                                                                                                                         |        |          
                          ┌┼┐                                         |   ,-.                                                                                                         |        |          
                           │                                          +--{   )                             ┌─────────────────────────────┐          ┌─────────────────────┐           |        |          
                          ┌┴┐                                         |   `-'                              │API Cadastro/Perfil (Backend)│          │Módulo Geolocalização│           '-.____.-'          
                     Empreendedor                                  App ACHOU! UI                           └─────────────────────────────┘          └─────────────────────┘           DB Perfis           
                           │     1. Acessa Gerenciar Perfil (CU07)       │                                                │                                    │                          │               
                           │────────────────────────────────────────────>│                                                │                                    │                          │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │            2. getDadosNegocio(ID)              │                                    │                          │               
                           │                                             │───────────────────────────────────────────────>│                                    │                          │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │                                                │                      3. buscarDados(ID)                       │               
                           │                                             │                                                │──────────────────────────────────────────────────────────────>│               
                           │                                             │                                                │                                    │                          │               
                           │                                             │                                                │                      4. retornarDados()                       │               
                           │                                             │                                                │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │          5. exibirFormulario(dados)            │                                    │                          │               
                           │                                             │<───────────────────────────────────────────────│                                    │                          │               
                           │                                             │                                                │                                    │                          │               
                           │6. editaDados(nome, descricao, **endereco**) │                                                │                                    │                          │               
                           │────────────────────────────────────────────>│                                                │                                    │                          │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │                                                │                                    │                          │               
          ╔════════════════╪═════════════════════════════╤═══════════════╪════════════════════════════════════════════════╪════════════════════════╗           │                          │               
          ║ <<EXTEND>> PUBLICAR OFERTA/DESTAQUE (CUEXT)  │               │                                                │                        ║           │                          │               
          ╟───────────────────────7. ativaOpcaoOferta(dadosOferta)       │                                                │                        ║           │                          │               
          ║                │────────────────────────────────────────────>│                                                │                        ║           │                          │               
          ║                │                                             │                                                │                        ║           │                          │               
          ║                │                                             │            8. validaDadosOferta()              │                        ║           │                          │               
          ║                │                                             │───────────────────────────────────────────────>│                        ║           │                          │               
          ╚════════════════╪═════════════════════════════════════════════╪════════════════════════════════════════════════╪════════════════════════╝           │                          │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │          9. salvarAlteracoes(dados)            │                                    │                          │               
                           │                                             │───────────────────────────────────────────────>│                                    │                          │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │                                                │    10. geolocalizar(endereco)      │                          │               
                           │                                             │                                                │───────────────────────────────────>│                          │               
                           │                                             │                                                │                                    │                          │               
                           │                                             │                                                │                                    │                          │               
                           │                            ╔══════╤═════════╪════════════════════════════════════════════════╪════════════════════════════════════╪══════════════════════════╪══════════════╗
                           │                            ║ ALT  │  Endereço Válido                                         │                                    │                          │              ║
                           │                            ╟──────┘         │                                                │                                    │                          │              ║
                           │                            ║                │                                                │     11. coordenadas(lat, lon)      │                          │              ║
                           │                            ║                │                                                │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                          │              ║
                           │                            ║                │                                                │                                    │                          │              ║
                           │                            ║                │                                                │             12. atualizarPerfil(dados, lat, lon)              │              ║
                           │                            ║                │                                                │──────────────────────────────────────────────────────────────>│              ║
                           │                            ║                │                                                │                                    │                          │              ║
                           │                            ║                │                                                │                        13. sucesso()                          │              ║
                           │                            ║                │                                                │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │              ║
                           │                            ║                │                                                │                                    │                          │              ║
                           │                            ║                │    14. exibirMensagem("Perfil atualizado")     │                                    │                          │              ║
                           │                            ║                │<───────────────────────────────────────────────│                                    │                          │              ║
                           │                            ╠════════════════╪════════════════════════════════════════════════╪════════════════════════════════════╪══════════════════════════╪══════════════╣
                           │                            ║ [Endereço Inválido]                                             │                                    │                          │              ║
                           │                            ║                │                                                │    11.1. erroGeolocalizacao()      │                          │              ║
                           │                            ║                │                                                │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│                          │              ║
                           │                            ║                │                                                │                                    │                          │              ║
                           │                            ║                │14.1. exibirErro("Endereço inválido. Corrija.") │                                    │                          │              ║
                           │                            ║                │<───────────────────────────────────────────────│                                    │                          │              ║
                           │                            ╚════════════════╪════════════════════════════════════════════════╪════════════════════════════════════╪══════════════════════════╪══════════════╝
                     Empreendedor                                  App ACHOU! UI                           ┌─────────────────────────────┐          ┌─────────────────────┐           DB Perfis           
                          ┌─┐                                         |   ,-.                              │API Cadastro/Perfil (Backend)│          │Módulo Geolocalização│            ,.-^^-._           
                          ║"│                                         +--{   )                             └─────────────────────────────┘          └─────────────────────┘           |-.____.-|          
                          └┬┘                                         |   `-'                                                                                                         |        |          
                          ┌┼┐                                                                                                                                                         |        |          
                           │                                                                                                                                                          |        |          
                          ┌┴┐                                                                                                                                                         '-.____.-'          

__________________________________________________________________________________________________________


# 6. Favoritar  

@startuml Sequencia_FavoritarNegocios

title 5.3 - Favoritar Negócios (CUC-02)

actor Consumidor
boundary "App ACHOU! UI" as UI
control "API de Interação (Backend)" as API
database "DB Relações (Favoritos)" as DB

' Fluxo: Adicionar/Remover Favorito
Consumidor -> UI : 1. clicaBotaoFavoritar(ID_Negocio)

UI -> API : 2. postComando(ID_Usuario, ID_Negocio)
note right of API
  Verifica estado atual (favoritado ou não)
end note

API -> DB : 3. buscarRelacao(ID_Usuario, ID_Negocio)
DB --> API : 4. retornarEstado(existeRelacao?)

alt Existe Relação (Desfavoritar)
  API -> DB : 5. deleteRelacao(ID_Usuario, ID_Negocio)
  DB --> API : 6. sucessoRemocao()
  API -> UI : 7. feedback(removido)
else Não Existe Relação (Favoritar)
  API -> DB : 5.1. postNovaRelacao(ID_Usuario, ID_Negocio)
  DB --> API : 6.1. sucessoInclusao()
  API -> UI : 7.1. feedback(favoritado)
end

UI -> Consumidor : 8. atualizarIconeFavorito()

@enduml
_________________________________________________________________________________
# ASCII - FAVORITAR

                                                          5.3 - Favoritar Negócios (CUC-02)                                                         
                                                                                                                                                            
          ┌─┐                                                                                                                     ,.-^^-._                  
          ║"│                                                                                                                    |-.____.-|                 
          └┬┘                                                                                                                    |        |                 
          ┌┼┐                               |   ,-.                                                                              |        |                 
           │                                +--{   )                     ┌──────────────────────────┐                            |        |                 
          ┌┴┐                               |   `-'                      │API de Interação (Backend)│                            '-.____.-'                 
      Consumidor                         App ACHOU! UI                   └──────────────────────────┘                     DB Relações (Favoritos)           
           │1. clicaBotaoFavoritar(ID_Negocio) │                                       │                                             │                      
           │──────────────────────────────────>│                                       │                                             │                      
           │                                   │                                       │                                             │                      
           │                                   │2. postComando(ID_Usuario, ID_Negocio) │                                             │                      
           │                                   │──────────────────────────────────────>│                                             │                      
           │                                   │                                       │                                             │                      
           │                                   │                                       │ ╔═══════════════════════════════════════════╗                      
           │                                   │                                       │ ║Verifica estado atual (favoritado ou não) ░║                      
           │                                   │                                       │ ╚═══════════════════════════════════════════╝                      
           │                                   │                                       │  3. buscarRelacao(ID_Usuario, ID_Negocio)   │                      
           │                                   │                                       │────────────────────────────────────────────>│                      
           │                                   │                                       │                                             │                      
           │                                   │                                       │     4. retornarEstado(existeRelacao?)       │                      
           │                                   │                                       │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │                      
           │                                   │                                       │                                             │                      
           │                                   │                                       │                                             │                      
           │                  ╔══════╤═════════╪═══════════════════════════════════════╪═════════════════════════════════════════════╪═════════════════════╗
           │                  ║ ALT  │  Existe Relação (Desfavoritar)                  │                                             │                     ║
           │                  ╟──────┘         │                                       │                                             │                     ║
           │                  ║                │                                       │  5. deleteRelacao(ID_Usuario, ID_Negocio)   │                     ║
           │                  ║                │                                       │────────────────────────────────────────────>│                     ║
           │                  ║                │                                       │                                             │                     ║
           │                  ║                │                                       │            6. sucessoRemocao()              │                     ║
           │                  ║                │                                       │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │                     ║
           │                  ║                │                                       │                                             │                     ║
           │                  ║                │        7. feedback(removido)          │                                             │                     ║
           │                  ║                │<──────────────────────────────────────│                                             │                     ║
           │                  ╠════════════════╪═══════════════════════════════════════╪═════════════════════════════════════════════╪═════════════════════╣
           │                  ║ [Não Existe Relação (Favoritar)]                       │                                             │                     ║
           │                  ║                │                                       │5.1. postNovaRelacao(ID_Usuario, ID_Negocio) │                     ║
           │                  ║                │                                       │────────────────────────────────────────────>│                     ║
           │                  ║                │                                       │                                             │                     ║
           │                  ║                │                                       │           6.1. sucessoInclusao()            │                     ║
           │                  ║                │                                       │<─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │                     ║
           │                  ║                │                                       │                                             │                     ║
           │                  ║                │      7.1. feedback(favoritado)        │                                             │                     ║
           │                  ║                │<──────────────────────────────────────│                                             │                     ║
           │                  ╚════════════════╪═══════════════════════════════════════╪═════════════════════════════════════════════╪═════════════════════╝
           │                                   │                                       │                                             │                      
           │   8. atualizarIconeFavorito()     │                                       │                                             │                      
           │<──────────────────────────────────│                                       │                                             │                      
      Consumidor                         App ACHOU! UI                   ┌──────────────────────────┐                     DB Relações (Favoritos)           
          ┌─┐                               |   ,-.                      │API de Interação (Backend)│                             ,.-^^-._                  
          ║"│                               +--{   )                     └──────────────────────────┘                            |-.____.-|                 
          └┬┘                               |   `-'                                                                              |        |                 
          ┌┼┐                                                                                                                    |        |                 
           │                                                                                                                     |        |                 
          ┌┴┐                                                                                                                    '-.____.-'                 


_____________________________________________________________________________________________________________________

# 7....
_____________________________________________________________________________
# ASCII 7...

__________________________________________________
# 8 CODIGO DIAGRAMA....

_________________________________________________
# ASCII 8 ...


_________________________________________________________________________________


