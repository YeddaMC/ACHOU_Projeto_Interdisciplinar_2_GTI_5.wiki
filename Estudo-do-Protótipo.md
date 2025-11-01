# 📚 Estudo de Lógica do Protótipo Achou! (Modelo Final T1 - T9)

Este modelo detalha o fluxo completo das 9 telas do protótipo e as regras de segurança e acesso.

## Fluxo 1: Acesso Inicial, Busca e Detalhes

| Tela | Elementos Visuais e Foco | Navegação e Regra de Acesso (RBAC) |
| :---: | :--- | :--- |
| **T1** | **Tela Inicial / Busca** | 1. **Cliques em Anúncios:** → **T4** (Detalhes). 2. **Header:** "Criar Minha Conta" → **T2** (Cadastro Simples). 3. **Header:** "Login" → **T3** (Login). |
| **T2** | **CADASTRO SIMPLES** (Para Todos) Formulário: Nome, E-mail, CPF, Senha e outros dados obrigatórios. **Foco:** Validação de identidade (CPF) para segurança e conformidade. | **Sucesso:** Conta criada. → Redireciona para **T3 (Login)**. **Link:** "Já tenho conta" → **T3** (Login). |
| **T3** | **LOGIN (Acesso à Conta)** Formulário para autenticação (E-mail e Senha). | **Sucesso:** Realiza o Login. → Retorna à **T1**. **Restrição:** Se o Login for exigido por uma ação em T4, retorna para **T4**. **Link:** "Criar Minha Conta" → **T2**. |
| **T4** | **Detalhes do Negócio** Informações completas do anúncio. Botões de Ação (Ligar, WhatsApp, Rota, Favoritar). | **Favoritar / Ações de Contato:** Se Deslogado → Redireciona para **T3** (Login). Se Logado → Executa a ação ou adiciona/remove aos Favoritos. |

## Fluxo 2: Gestão de Conta e Anúncios (RBAC)

O gerenciamento de dados deve ser CRUD completo, respeitando o limite de 1 anúncio.

| Tela | Propósito e Elementos Visuais | Ações Principais e Destinos |
| :---: | :--- | :--- |
| **T5** | **PERFIL PESSOAL (CRUD Pessoal)** (Todos Logados) Edição (U) de dados pessoais. **Foco:** CRUD para dados do usuário, incluindo Exclusão (D) da conta (via T9). | **Ações:** "Excluir Conta" → **T9** (Políticas/Exclusão). **Navegação:** Retorno (Histórico de Navegação). |
| **T6** | **MENU DE GESTÃO** (Apenas Empreendedor/Anunciante) Tela de desambiguação após o clique no Perfil. | **Opções:** 1. **"Gerenciar Perfil Pessoal"** → **T5**. 2. **"Gerenciar Negócio (1 Anúncio)"** → **T8**. **Condição:** Apenas se o usuário já possui um negócio cadastrado. |
| **T7** | **Criação/Edição de Negócio (CRUD Anúncio)** (Todos Logados) Formulário ÚNICO de cadastro ou edição do anúncio existente. | **Regra:** Implementa as ações **Criar (C)** (se 0 anúncios) ou **Atualizar (U)** (se 1 anúncio). **Sucesso:** Salva/Atualiza o anúncio. → **T8** (Painel de Gestão). **Condição:** Acesso via Header "Anunciar" ou via T8. |
| **T8** | **PAINEL DE GESTÃO (CRUD Anúncio)** (Apenas Empreendedor/Anunciante) Visualização do **ÚNICO** anúncio cadastrado. | **Regra:** Exibe detalhes do único anúncio (Ler/R). Botões: "Editar Anúncio" → **T7**. Botão "Excluir Anúncio" (Delete/D) → Exclusão do anúncio. **Navegação:** Retorno (Histórico de Navegação, geralmente T6). |

## Fluxo 3: Tela de Apoio e Regras de Segurança

| Tela | Origem Comum | Regras e Propósito |
| :---: | :--- | :--- |
| **T9** | **Termos e Políticas** | **Origem:** T2 (Cadastro) ou T5 (Excluir Conta). **Propósito:** Exibe as regras de uso e privacidade. O link de exclusão em T5 usa T9 para simular o processo de encerramento da conta.-Na exclusão de conta, T9 funciona como a tela de confirmação e documentação legal (LGPD) antes do logout final. |

---

## 🔒 Requisitos de Segurança e Autenticidade (LGPD e Cibersegurança)

| Campo | Propósito | Regra de Negócio (Rigor / Cibersegurança) |
| :--- | :--- | :--- |
| **Nome Completo** | Identificação do usuário. | Obrigatório. Usado para verificação cruzada com o CPF. |
| **CPF** | **Validação de Identidade.** Garante que o usuário é uma pessoa real. | **Obrigatório e Validável.** Requer **validação externa** para confirmar autenticidade (CPF + Nome + Data de Nascimento). |
| **Data de Nascimento** | Auxilia na validação do CPF e confirma maioridade. | Obrigatório. |
| **E-mail** | **Login** e canal de comunicação. | **Obrigatório e Único.** Requer **validação por *token*** (o usuário deve clicar em link de ativação) antes do primeiro Login. |
| **Senha** | Acesso seguro. | **Obrigatório.** Deve usar *hashing* seguro. Requisitos de complexidade alta. |
| **Telefone (Celular)** | Autenticação de dois fatores (2FA). | Altamente recomendado. Permite **validação por SMS** para aumentar a segurança. |
| **Aceite de Termos e Políticas (T9)** | Conformidade LGPD/Legal. | **Obrigatório (Checkbox).** O sistema deve registrar o horário e a versão dos termos aceitos. |