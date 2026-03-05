# SPRINT BACKLOG (Ciclos de 2 Semanas)

# SPRINT 0: Concepção, Alinhamento e Governança
**Foco:** Transição Ágil, Definição do MVP e Nivelamento Técnico.

|-- 0.1 Imersão e Auditoria Técnica

|   |-- Análise detalhada das solicitações de entrega e critérios acadêmicos

|   |-- Revisão técnica dos feedbacks do WIPEX (Projeto 1)

|   |-- Auditoria de requisitos para garantir cobertura na estrutura ágil

|-- 0.2  Lean Inception e Nivelamento

|   |--  "É/NÃO É/FAZ/NÃO FAZ" e definição do MVP

|   |-- Realização de Dojos para nivelamento técnico (React Native + Firebase)

|   |-- Revisão  de Persona e Jornada do Usuário (PI1)

|-- 0.3 Setup de Gestão e Repositório

|   |-- Organização do Repositório (Versionamento 2.0)

|   |-- Configuração do GitHub Projects (Kanban, Tabela e Roadmap sincronizados)

|   |-- Estruturação do Product Backlog e Matriz de Rastreabilidade (US x CU)

---

# SPRINT 1: Infraestrutura e Módulo de Acesso
**Foco:** Setup Técnico e Identidade do Usuário.

|-- 1.1 Setup de Desenvolvimento (Infraestrutura)

|   |-- Instalar Node.js, NPM/Yarn e configurar emulador (Android)

|   |-- Iniciar Projeto React Native e configurar Firebase (Auth e Firestore)

|   |-- Configurar hospedagem de imagens (definir stack)

|-- 1.2 Módulo de Cadastro e Login (US01, US02)

|   |-- Implementar Tela de Cadastro (T2) com lógica de captura de dados

|   |-- Integrar Firebase Auth para criação e autenticação de usuários

|   |-- Implementar Tela de Login (T3) com persistência de acesso

|-- 1.3 Gestão de Perfil Inicial (US10)

|   |-- Criar documento inicial na coleção "Users" no Firestore

|   |-- Implementar Tela de Perfil (T5) para visualização de dados básicos

---

# SPRINT 2: Inventário de Anúncios e Mídia
**Foco:** Estruturação de Dados e Upload de Conteúdo.

|-- 2.1 Estrutura de Armazenamento (US04)

|   |-- Criar Coleção "Ads" no Firestore com regras de segurança

|   |-- Configurar Firebase Storage (Pastas para Fotos de Negócios)

|-- 2.2 Interface de Cadastro (T6)

|   |-- Implementar Formulário Completo (Nome, Descrição, Telefone, Categoria)

|   |-- Criar seletor de galeria de imagens no dispositivo

|   |-- Implementar lógica de Upload e geração de URL pública no Storage

|-- 2.3 Persistência de Dados

|   |-- Vincular ID do Anunciante ao documento do anúncio no banco

---

# SPRINT 3: Inteligência Geográfica e Validação
**Foco:** Geolocalização e Massa de Dados para Testes.

|-- 3.1 Geolocalização e Geocoding (US04)

|   |-- Integrar API de Mapas para serviço de Geocoding

|   |-- Implementar lógica de conversão (Endereço escrito para Latitude/Longitude)

|   |-- Configurar captura de GPS automático via dispositivo para o usuário

|-- 3.2 Validação de Dados (SEED)

|   |-- Realizar carga manual (SEED) de 10 anúncios reais com fotos e endereços

|   |-- Testar a precisão das coordenadas geradas no banco de dados

---

# SPRINT 4: Entrega do Negócio Principal