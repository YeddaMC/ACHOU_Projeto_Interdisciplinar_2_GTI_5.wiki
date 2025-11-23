# 📚 Estudo de Lógica do Protótipo Achou! (T1 - T9)

Este documento detalha o fluxo completo das 9 telas do protótipo e as regras de segurança e acesso.

---

## Fluxo 1: Acesso Inicial, Busca e Detalhes

| Tela | Elementos Visuais e Foco | Navegação e Regra de Acesso (RBAC) |
| :---: | :--- | :--- |
| **T1** | **Tela Inicial / Busca** | 1. **Cliques em Anúncios:** → **T4** (Detalhes).  
| | | 2. **Header:** "Criar Minha Conta" → **T2** (Cadastro Simples).  
| | | 3. **Header:** "Login" → **T3** (Login). |
| **T2** | **CADASTRO SIMPLES** (Para Todos) Formulário: Nome, E‑mail, CPF, Senha e outros dados necessários. **Foco:** Validação para segurança e conformidade. | **Sucesso:** Conta criada → Redireciona para **T3 (Login)**.  
| | | **Link:** "Já tenho conta" → **T3** (Login). |
| **T3** | **LOGIN (Acesso à Conta)** Formulário para autenticação (E‑mail e Senha). | **Sucesso:** Realiza o Login → Retorna à **T1** (ou para a tela de origem se login foi exigido por uma ação).  
| | | **Link:** "Criar Minha Conta" → **T2**. |
| **T4** | **Detalhes do Negócio** Informações completas do anúncio. Botões de Ação (Ligar, WhatsApp, Rota, Favoritar). | **Favoritar / Ações de Contato:** Se deslogado → Redireciona para **T3** (Login). Se logado → Executa a ação ou adiciona/remove dos Favoritos. |

---

## Fluxo 2: Gestão de Conta e Anúncios (RBAC)

> Observação: neste modelo o sistema admite apenas 1 (um) anúncio por usuário; regras abaixo respeitam esse limite.

| Tela | Propósito e Elementos Visuais | Ações Principais e Destinos |
| :---: | :--- | :--- |
| **T5** | **PERFIL PESSOAL (CRUD Pessoal)** (Usuários logados) Edição (U) de dados pessoais. **Foco:** CRUD para dados do usuário, incluindo exclusão (D) da conta. | **Ações:** "Excluir Conta" → **T9** (Termos/Políticas/Confirmação). **Navegação:** Retorno ao histórico. |
| **T6** | **MENU DE GESTÃO** (Apenas Empreendedor/Anunciante) Tela de desambiguação após o clique no Perfil (ou menu de anunciante). | **Opções:** 1. **Gerenciar Perfil Pessoal** → **T5**. 2. **Gerenciar Negócio (1 Anúncio)** → **T8** (Painel de Gestão). **Condição:** Apenas se o usuário já possui um negócio cadastrado. |
| **T7** | **Criação/Edição de Negócio (CRUD Anúncio)** (Usuários logados) Formulário único de cadastro ou edição do anúncio existente. | **Regra:** Criar (C) se 0 anúncios; Atualizar (U) se 1 anúncio. **Sucesso:** Salva/Atualiza → **T8** (Painel de Gestão). **Condição:** Acesso via Header "Anunciar" ou via T8/T6. |
| **T8** | **PAINEL DE GESTÃO (CRUD Anúncio)** (Apenas Empreendedor/Anunciante) Visualização do único anúncio cadastrado. | **Regra:** Exibe detalhes do único anúncio (Ler/R). Botões: "Editar Anúncio" → **T7**; "Excluir Anúncio" → ação de delete (confirmação). **Navegação:** Retorno (geralmente para T6). |

---

## Fluxo 3: Tela de Apoio e Regras de Segurança

| Tela | Origem Comum | Regras e Propósito |
| :---: | :--- | :--- |
| **T9** | **Termos e Políticas** | **Origem:** Acessível de T2 (Cadastro) e T5 (Exclusão de Conta).  
| | | **Propósito:** Exibe regras de uso e privacidade. Em fluxos de exclusão, T9 funciona como tela de confirmação/documentação legal (LGPD) antes do encerramento final da conta. |

---

## 🔒 Requisitos de Segurança e Autenticidade (LGPD e Cibersegurança)

> Observação geral: o protótipo atual armazena dados localmente; para produção é obrigatório integrar backend com armazenamento seguro, hashing de senhas, logs de auditoria e procedimentos de exclusão conforme LGPD.

| Campo | Propósito | Regra de Negócio / Segurança |
| :--- | :--- | :--- |
| **Nome Completo** | Identificação do usuário. | Obrigatório. Usado para verificação cruzada com o CPF. |
| **CPF** | Validação de identidade. | Obrigatório e verificável. Recomenda‑se validação externa (ex.: serviços oficiais) para confirmar autenticidade (CPF + Nome + Data de Nascimento). |
| **Data de Nascimento** | Valida maioridade e auxilia a verificação do CPF. | Obrigatório. |
| **E‑mail** | Identificador único e canal de comunicação. | Obrigatório e único. Requer verificação por token (confirmação por link) antes do primeiro login. |
| **Senha** | Credencial de acesso. | Obrigatório. Deve ser armazenada com hashing seguro (bcrypt/argon2) e atender requisitos de robustez. |
| **Telefone (Celular)** | Suporte a 2FA e recuperação de conta. | Recomendado. Permitir validação via SMS ou outro segundo fator. |
| **Aceite de Termos e Políticas (T9)** | Comprovação de consentimento e conformidade LGPD. | Obrigatório (checkbox). Registrar versão dos termos e timestamp do aceite. |

---


> 