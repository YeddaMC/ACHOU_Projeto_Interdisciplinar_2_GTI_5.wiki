| Fluxo | Telas Envolvidas | Descrição |
| :--- | :--- | :--- |
| **Fluxo 1: Acesso Inicial, Busca e Detalhes** | T1, T2, T3, T4 | Telas de Home/Busca, Cadastro, Login e Detalhes do Anúncio. |
| **Fluxo 2: Gestão de Conta e Anúncios (RBAC)** | T5, T6, T7, T8 | Telas de Perfil Pessoal, Menu de Gestão, Edição de Negócio e Painel de Gestão. |
| **Fluxo 3: Tela de Apoio e Regras de Segurança** | T9 | Tela de Termos e Políticas (LGPD). |

---

Total de Telas Únicas: T1, T2, T3, T4, T5, T6, T7, T8, T9.

______________________________________________________________________________________
# Telas e Wireframes — Prototipo ACHOU!

Total de Telas Únicas: T1, T2, T3, T4, T5, T6, T7, T8, T9.

O total é de **9 Telas**.

---

#### **TELA 1: Tela Inicial / Busca (Home)**
- Objetivo: Busca por negócios próximos; visualizar lista em cards com preview rápido.
- Componentes importantes:
  - Indicador de localização/ícone no navbar (acessa diálogo de localização).
  - Filtros (categoria) e botão de busca.
  - Card de resultado: imagem, categoria (Badge), nome, descrição curta, localização e CEP.
  - Indicador visual de favorito: `Heart` no canto inferior direito do card (overlay). No protótipo atual é apenas indicador visual (pointer-events-none) — não bloqueia abrir detalhe.
- Regras específicas implementadas:
  - O CEP foi movido para o controle de localização (não fica na barra de filtros principal).
  - Quando existirem coordenadas do usuário (GPS) ou centro definido por CEP, a busca é filtrada por distância (Haversine).
  - Raio padrão: equivalente a 15 minutos de caminhada (~1,25 km) — filtro usa velocidade de caminhada.

Wireframe (esboço):

++----------------------------------------+
| [Localização Atual]   [Barra de Busca]|
|----------------------------------------|
| [Tags/Filtros: Promoções, Alimentação, |
|  Serviços, etc...]                     |
|----------------------------------------|
|        [ÁREA DO MAPA COM PINOS]        |
|----------------------------------------|
|                                       |
| [CARD: Nome Negócio  • raio 1,25 km]   |
| [DESCRIÇÃO CURTA]                     |
|                                       |
|----------------------------------------|
|                                       |
| [HEADER: Criar Minha Conta (-> T2)]   |
| [HEADER: Login (-> T3)]               |
++----------------------------------------+

---

#### **TELA 2: Criar Conta (Cadastro)**
- Objetivo: permitir criação de conta de usuário.
- Campos: nome, e‑mail, senha, telefone (atualmente tela simples de formulário).
- Fluxo:
  - Usuário preenche e envia → validações básicas → criação de perfil local (protótipo) → redireciona para T1.

Wireframe (esboço):

+----------------------------------------+
| [Logo / Voltar]                        |
|----------------------------------------|
| Nome Completo                          |
| [ input ]                              |
|----------------------------------------|
| E-mail                                 |
| [ input ]                              |
|----------------------------------------|
| Senha                                  |
| [ input ]                              |
|----------------------------------------|
| Telefone                               |
| [ input ]                              |
|----------------------------------------|
| [Botão Criar Conta]  [Botão Voltar]    |
----------------------------------------+


---

#### **TELA 3: Login**
- Objetivo: autenticação do usuário.
- Campos: e‑mail/usuário e senha.
- Fluxo: após login, navegar para T1 ou T5 conforme ação do usuário.

Wireframe (esboço):

+----------------------------------------+
| [Logo / Voltar]                        |
|----------------------------------------|
| E-mail ou usuário                      |
| [ input ]                              |
|----------------------------------------|
| Senha                                  |
| [ input ]                              |
| [ ] Lembrar-me    [Esqueci a senha]    |
|----------------------------------------|
| [Botão Entrar]                         |
| [Link: Criar Conta -> T2]              |
----------------------------------------+

---

#### **TELA 4: Visualização de Anúncio (Detalhes)**
- Objetivo: mostrar todos os detalhes do anúncio.
- Comportamento implementado:
  - A descrição exibida na tela de detalhe é truncada a 200 caracteres com reticências.
  - Mostra cálculos de distância/tempo para três meios (caminhar, bicicleta, carro) usando Haversine entre o centro definido (GPS/CEP) e as coordenadas do anúncio.
  - O botão de favoritar nesta tela funciona (toggle) e atualiza `favorites` no contexto.

Wireframe (esboço):

++----------------------------------------+
| [Botão Voltar]                         |
|----------------------------------------|
| [Imagem principal (full-width)]        |
|----------------------------------------|
| [Badge Categoria]   [Nome do Negócio]  |
| [Botão Favoritar (interativo no protótipo de detalhe)] |
|----------------------------------------|
| [Descrição truncada a 200 chars]       |
|----------------------------------------|
| 📍 Localização                          |
| 📞 Telefone (se visível)               |
|                                        |
| Distâncias estimadas:                  |
| 🚶 Caminhar: X km • ~Y min             |
| 🚲 Bicicleta: X km • ~Y min            |
| 🚗 Carro: X km • ~Y min                |
++----------------------------------------+

---

#### **TELA 5: Perfil Pessoal (Meu Perfil)**
- Objetivo: gerenciar conta de usuário (visualizar dados, atualizar perfil, excluir conta).
- Componentes:
  - Avatar com iniciais, dados (nome, e‑mail, telefone, data de criação).
  - Botões: Meus Favoritos (T9), Atualizar Perfil (Dialog), Excluir Conta.
- Exclusão de conta (LGPD):
  - Ao clicar em "Excluir Conta" abre um diálogo de confirmação na própria tela (não redireciona).
  - Diálogo exige confirmação explícita: texto de aviso sobre irreversibilidade e botão **"Sim, desejo excluir meus dados"**. Ao confirmar, o protótipo limpa estado local (logout, limpa `userProfile` e `favorites`) e volta para T1.
  - Observação: para produção, recomenda‑se exigir confirmação adicional (digitar "EXCLUIR") ou integrar backend.

  Wireframe (esboço):

  +----------------------------------------+
  | [Voltar]                               |
  |----------------------------------------|
  |               [ Avatar ]               |
  |          Nome Completo (iniciais)      |
  |----------------------------------------|
  | E-mail: user@example.com               |
  | Telefone: (11) 9xxxx-xxxx              |
  | Data criação: 01/01/2025               |
  |----------------------------------------|
  | [Meus Favoritos -> T9]  [Atualizar Perfil]
  |----------------------------------------|
  | [Excluir Conta (abre diálogo LGPD)]    |
  ----------------------------------------+

---

#### **TELA 6: Criar / Editar Anúncio**
- Observações importantes (implementadas):
  - `ImageUploader` configurado para aceita apenas 1 arquivo (`multiple={false}`, `maxFiles={1}`), com preview, botão "Alterar" e botão "Remover" (trash icon).
  - Campos `street` (Rua) e `number` (Número) foram adicionados como opcionais para testes; `location` (texto) e `cep` permanecem.
  - Campos de contato têm flags de visibilidade por campo (checkboxes) para controlar o que aparece no anúncio público.
  - Ao salvar, os valores são normalizados (URLs recebem `https://` se ausente) e o novo anúncio é adicionado ao `businesses` do contexto com `id` incremental.

Wireframe (esboço):

++----------------------------------------+
| [Botão Voltar]                         |
|----------------------------------------|
| Formulário:                             |
| - Nome do Negócio (text)               |
| - Categoria (select)                   |
| - Localização (text livre)             |
| - CEP                                  |
| - Rua (opcional)                       |
| - Número (opcional)                    |
| - Telefone / WhatsApp / E‑mail / Site  |
|   (cada um com checkbox: mostrar/no mostrar)
| - Instagram / Facebook / Pinterest (URL + checkbox de visibilidade)
| - Imagem (ImageUploader, 1 arquivo, preview)
| - Descrição (edição até 500; visualização truncada a 200)
| - Botão Salvar e Publicar               |
++----------------------------------------+

---

#### **TELA 7: Painel de Gestão (meu anúncio)**
- Objetivo: permitir ao usuário gerenciar seu(s) anúncio(s).
- Componentes:
  - Cartão com resumo do meu negócio (nome), botões: Editar (vai para T6), Visualizar Meu Anúncio (vai para T4).
  - Botão para gerenciar conta (vai para T5).
- Observação: no protótipo o último anúncio da lista `businesses` é tratado como o anúncio do usuário.

Wireframe (esboço):

+----------------------------------------+
| [Voltar]                               |
|----------------------------------------|
| Meu Negócio                             |
| [Imagem small]  Nome do negócio         |
| Categoria: Restaurante                  |
|----------------------------------------|
| [Editar (-> T6)]  [Visualizar (-> T4)] |
|----------------------------------------|
| Configurações da Conta                  |
| [Gerenciar Minha Conta -> T5]           |
----------------------------------------+

---

#### **TELA 8: Políticas de Privacidade / LGPD**
- Objetivo: exibir a Política de Privacidade e direitos do titular.
- Conteúdo (resumido do protótipo):
  - Coleta de dados: campos coletados (nome, e‑mail, telefone, imagens, localização quando permitida).
  - Uso dos dados: fornecer serviço, comunicações, prevenção de fraudes.
  - Compartilhamento de dados: NÃO vendemos dados; podemos compartilhar com provedores de serviço; e **podemos divulgar dados mediante requisição legal, ordem judicial ou requisição de autoridade competente** — quando possível notificaremos o titular.
  - Direitos do titular, retenção, segurança e contato (e‑mail de privacidade: `privacidade@empreendalocal.com.br`).
- Observação: texto já atualizado no componente `T8Politicas`.

---

#### **TELA 9: Favoritos**
- Objetivo: listar anúncios favoritados pelo usuário.
- Comportamento:
  - Mostra cards filtrados por `favorites` do contexto.
  - Clique em card → abre T4 (detalhe).

---

## Convenções e Notas Técnicas
- Tn = Tela n (ex.: T1 = Tela Inicial).
- Distância e tempo: cálculo via função Haversine no protótipo; raio de busca derivado de minutos × velocidade média (padrão caminhada = 5 km/h). Valores mostrados nas telas são aproximados.
- Localização:
  - O centro da busca é prioridade: GPS (quando autorizado) → CEP mapeado nos mocks → fallback para coordenadas do anúncio selecionado.
  - A tela de configuração de localização está acessível pelo ícone de localização na navbar e permite escolher modo GPS/CEP/Endereço (no protótipo o geocoding não foi integrado; usa mocks para CEP).
- Favoritos:
  - Indicador no card da listagem (T1) é visual; o controle interativo existe na tela de detalhe (T4) que atualiza o estado `favorites`.
- Exclusões e LGPD:
  - A exclusão no protótipo limpa o estado local. Para conformidade completa em produção, implemente fluxo backend + logs de auditoria e opção de confirmação extra (ex.: digitar palavra-chave).

