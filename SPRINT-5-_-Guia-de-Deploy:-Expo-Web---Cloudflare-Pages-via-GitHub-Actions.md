
# 🚀 Guia de Deploy: Expo Web + Cloudflare Pages via GitHub Actions

Este guia documenta o passo a passo completo que realizamos para configurar a integração contínua (CI/CD) de um aplicativo Expo Web, injetando variáveis de ambiente do Firebase e Cloudinary, e realizando o deploy automático no Cloudflare Pages. 

📺 [Vídeo Deploy Automatizado](https://drive.google.com/file/d/1GMN-xeY6ybpEBOIthsXMeDoEooyp8c7H/view?usp=sharing)
---

## 🛠️ Parte 1: Coletar as chaves e tokens

Antes de configurar o GitHub, acesse as plataformas externas para obter as credenciais necessárias.

### 1. Coletar credenciais do Firebase
1. Acesse o [Firebase Console](https://console.firebase.google.com/).
2. Clique no projeto desejado.
3. Clique no ícone de **Engrenagem** (Configurações do Projeto) no menu lateral esquerdo e selecione **Configurações do projeto**.
4. Acesse a aba **Geral** e role até a seção **Seus aplicativos**.
5. Copie os valores de dentro do objeto `firebaseConfig`:
   * `apiKey`
   * `authDomain`
   * `projectId`
   * `storageBucket`
   * `messagingSenderId`
   * `appId`
   * `measurementId`

### 2. Coletar credenciais do Cloudinary
1. Acesse o painel do [Cloudinary](https://cloudinary.com/).
2. Entre no **Dashboard** principal.
3. Copie o valor exibido no campo **Cloud Name**.

### 3. Coletar credenciais da Cloudflare
1. Acesse a página inicial do painel da [Cloudflare](https://dash.cloudflare.com/).
2. Olhe a barra de endereços do navegador e copie o código numérico longo que aparece logo após a barra principal (ex: `dash.cloudflare.com/seu-id-de-conta-aqui`). Este é o **Account ID**.
3. No canto superior direito, clique no ícone de perfil e selecione **Meu Perfil**.
4. No menu esquerdo, clique em **Tokens de API**.
5. Clique em **Criar token**.
6. Selecione o modelo **Editar Cloudflare Workers** (ou crie um com permissões de escrita para o Cloudflare Pages).
7. Salve e copie o token gerado.

---

## 🔐 Parte 2: Armazenar os segredos no GitHub

Guarde todas as chaves coletadas dentro do cofre de segurança do repositório para que o robô do GitHub Actions possa utilizá-las com segurança.

1. Abra o repositório no **GitHub**.
2. Clique na aba **Settings** (Configurações) no menu superior.
3. No menu lateral esquerdo, expanda a seção **Secrets and variables** e clique em **Actions**.
4. Clique no botão verde **New repository secret**.
5. Crie os segredos um por um, inserindo o nome em letras maiúsculas no campo *Name* e o valor copiado no campo *Secret*:
   * `FIREBASE_API_KEY`
   * `FIREBASE_AUTH_DOMAIN`
   * `FIREBASE_PROJECT_ID`
   * `FIREBASE_STORAGE_BUCKET`
   * `FIREBASE_MESSAGING_SENDER_ID`
   * `FIREBASE_APP_ID`
   * `FIREBASE_MEASUREMENT_ID`
   * `EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME`
   * `CLOUDFLARE_ACCOUNT_ID`
   * `CLOUDFLARE_API_TOKEN`

---

## 💻 Parte 3: Criar o arquivo de configuração no VS Code

Crie a estrutura de automação diretamente no código do aplicativo para instruir o GitHub Actions.

1. Abra o projeto no **VS Code**.
2. Na raiz do projeto, crie uma pasta chamada `.github`.
3. Dentro dela, crie uma subpasta chamada `workflows`.
4. Dentro de `workflows`, crie um arquivo chamado `deploy.yml`.
5. Para que o robô do GitHub Actions consiga automatizar o processo, é preciso criar um arquivo de **Workflow** (fluxo de trabalho). Esse arquivo serve como um manual de instruções para o servidor do GitHub. Ele dita o passo a passo que a máquina virtual deve seguir: baixar o código, preparar o Node.js, instalar as dependências e gerar os arquivos finais.

O nosso arquivo ficou estruturado com uma seção chamada `env:` (ambiente). É exatamente aqui que entram as chaves e tokens de segurança: mas o arquivo não expõe nenhuma senha explicitamente. Em vez disso, ele faz uma ponte segura que pega as chaves escondidas no cofre do GitHub (`${{ secrets.FIREBASE_API_KEY }}`) e as injeta com o prefixo `EXPO_PUBLIC_` que o Expo Web exige para conseguir compilar o aplicativo com acesso ao Firebase e ao Cloudinary.

O código do nosso arquivo ficou assim::

```yaml
name: Deploy Expo Web to Cloudflare Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    permissions:
      contents: read

    env:
      EXPO_PUBLIC_FIREBASE_API_KEY: ${{ secrets.FIREBASE_API_KEY }}
      EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN: ${{ secrets.FIREBASE_AUTH_DOMAIN }}
      EXPO_PUBLIC_FIREBASE_PROJECT_ID: ${{ secrets.FIREBASE_PROJECT_ID }}
      EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET: ${{ secrets.FIREBASE_STORAGE_BUCKET }}
      EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID: ${{ secrets.FIREBASE_MESSAGING_SENDER_ID }}
      EXPO_PUBLIC_FIREBASE_APP_ID: ${{ secrets.FIREBASE_APP_ID }}
      EXPO_PUBLIC_FIREBASE_MEASUREMENT_ID: ${{ secrets.FIREBASE_MEASUREMENT_ID }}
      EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME: ${{ secrets.CLOUDINARY_CLOUD_NAME }}

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run:  npm ci --legacy-peer-deps

      - name: Build Expo web export
        run: npx expo export -p web

      - name: Deploy to Cloudflare Pages
        uses: cloudflare/pages-action@v1
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          projectName: "achou-web" # Esse será o nome usado pela Cloudflare para gerar o link (ex: [https://achou-web.pages.dev](https://achou-web.pages.dev))
          directory: dist

---

## ☁️ Parte 4: Criar o projeto Pages na Cloudflare

Prepare o destino da hospedagem configurando o repositório como um projeto Pages (evitando a criação de um Worker).

1. Acesse o painel da **Cloudflare**.
2. Clique em **Workers e Pages** no menu esquerdo.
3. Clique em **Criar aplicativo**.
4. Selecione especificamente a aba **Pages**.
5. Clique em **Conectar ao Git**.
6. Selecione o repositório do GitHub do projeto.
7. Altere o campo **Nome do projeto** para corresponder exatamente ao nome definido no arquivo YAML (`achou-web`).
8. Deixe o campo **Comando de build** completamente em branco/vazio, pois o GitHub Actions fará o build pesado.
9. Salve e conclua a criação do projeto.

---

## 🚀 Parte 5: Executar o Deploy no GitHub Actions

Dispare o processo final de compilação e publicação do site.

1. Acesse o repositório no **GitHub**.
2. Clique na aba **Actions** no menu superior.
3. No menu lateral esquerdo, selecione o fluxo **Deploy Expo Web to Cloudflare Pages**.
4. No lado direito da tela, clique no menu suspenso **Run workflow**.
5. Certifique-se de que a branch `main` está selecionada e clique no botão verde **Run workflow**.
6. Clique na execução iniciada (marcada com uma bolinha amarela) para acompanhar o progresso dos logs no terminal.
7. Aguarde a finalização do processo até que o status mude para verde.

---

## 🔗 Onde encontrar o link do site publicado?

Assim que a bolinha do GitHub Actions mudar para **Verde (Success)**, você poderá encontrar o link do seu site de duas formas:

### 1. No terminal do próprio GitHub Actions
Ao clicar na tarefa concluída no GitHub Actions, abra o passo **Deploy to Cloudflare Pages**. No final das linhas de comando do terminal, o robô exibirá uma mensagem de sucesso com o link permanente e o link temporário daquela build específica:
> `✨ Deployment complete! Take a peek over at https://xxxxxxx.achou-web.pages.dev`

### 2. No painel da Cloudflare
1. Acesse o painel da **Cloudflare** e vá em **Workers e Pages**.
2. Clique no seu projeto (`achou-web`).
3. Logo no topo da página, abaixo do nome do projeto, haverá o campo **Domínio de produção** (Production domain) com o link oficial e definitivo do seu site (ex: `https://achou-web.pages.dev`).




![VÍDEO](https://github.com/user-attachments/assets/275f1bae-e481-4e60-a2d7-1409eb6a810a)
