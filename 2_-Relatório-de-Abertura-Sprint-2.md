# 2_ Relatório de Abertura Sprint 2


📅 Identificação da Sprint

* **Sprint:** Sprint 2 – Anúncios e Inteligência de Dados


🎯 Objetivo de Negócio e Metas Técnicas

 Este ciclo foca em permitir o cadastro completo de anúncios na interface com captura automatizada de endereço por CEP, conversão em coordenadas geográficas (Latitude e Longitude) via geocodificação e armazenamento em nuvem de imagens vinculadas diretamente ao banco de dados NoSQL.

Principais Focos de Entrega:
* Estruturar o esquema e as regras de coleções para anúncios no DB - Cloud Firestore.
* Configurar o armazenamento em nuvem e a estratégia de upload/limpeza via Cloudinary .
* Construir as interfaces  e as operações de CRUD para criação e gerenciamento de anúncios.
* Integrar as APIs de consumo externo ViaCEP e Nominatim para automação de geolocalização.

📋 Sprint Backlog Priorizado

| ID | Item de Entrega / Abordagem Técnica | Funcionalidade Avaliada | Critério de Aceite / Descrição Técnica | Prioridade | Estado Inicial |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **US04** | Modelagem do Schema Firestore<br>Abordagem: Modelagem NoSQL | Estrutura de Dados | Definição dos campos da Coleção Anúncios contendo dados textuais, array de mídias e geolocalização. | Altíssima | ⬜ PENDENTE |
| **RNF** | Integração Cloudinary SDK<br>Abordagem: Configuração de Infraestrutura | Armazenamento de Mídia | Configuração das credenciais do projeto e criação do fluxo de upload via API para imagens. | Altíssima | ⬜ PENDENTE |
| **US04** | Vincular URL da Mídia ao DB<br>Abordagem: Integração de Sistemas | Persistência de Mídia | Implementação lógica para capturar o retorno do Cloudinary e persistir as strings das URLs no Firestore. | Altíssima | ⬜ PENDENTE |
| **US04** | Layout do Formulário (Tela 6)<br>Abordagem: Desenvolvimento de Funcionalidades | Interface de Anúncios | Construção da UI do formulário de cadastro de anúncio respeitando o guia de estilos visual. | Alta | ⬜ PENDENTE |
| **US04** | CRUD do Anúncio (Front-end)<br>Abordagem: Desenvolvimento de Funcionalidades | Fluxo Operacional | Implementação das visões de Detalhes, Edição e Exclusão funcional de anúncios na interface. | Altíssima | ⬜ PENDENTE |
| **RNF** | Lógica de Limpeza de Mídia<br>Abordagem: Otimização de Sistemas | Governança de Recursos | Gatilho para chamada de API de exclusão (Destroy) no Cloudinary quando o anúncio for deletado. | Alta | ⬜ PENDENTE |
| **US05** | Integração da API ViaCEP<br>Abordagem: Integração de Sistemas | Automação de Endereço | Função de gatilho no campo CEP para preenchimento automático de rua, bairro e cidade. | Altíssima | ⬜ PENDENTE |
| **US05** | Geocodificação via Nominatim<br>Abordagem: Inteligência de Dados | Captura de Coordenadas | Conversão dos dados de endereço em Latitude e Longitude em tempo real de cadastro. | Altíssima | ⬜ PENDENTE |
| **RNF** | Preparação e Scripts SEED<br>Abordagem: Carga de Dados | Massa de Testes | Script de carga contendo 10 estabelecimentos locais com coordenadas pré-validadas no banco. | Média | ⬜ PENDENTE |
| **RNF** | Homologação de Geolocalização<br>Abordagem: Validação Técnica | Teste de Proximidade | Validação de retorno das distâncias corretas calculadas a partir de uma coordenada central fixa. | Alta | ⬜ PENDENTE |

🛡️ Definição de Pronto (Definition of Done - DoD)

Para que os itens deste backlog sejam considerados formalmente "Concluídos" ao final da Sprint 2, eles deverão cumprir os seguintes requisitos:
* Coleção de anúncios estruturada no Firestore respondendo a requisições de leitura e escrita.
* Upload de imagens operacional enviando arquivos para o Cloudflare/Cloudinary e vinculando a URL gerada ao banco.
* Interface de CRUD operando sem quebras de layout e limpando as imagens associadas na exclusão de itens.
* Campos de endereço preenchidos de forma automatizada ao digitar um CEP válido no formulário.
* Popular coleção anúncios e testar o sucesso em retornar coordenadas geográficas válidas.

