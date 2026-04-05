### 🛠️ ETAPA 1: Configuração do Padrão (Fazer apenas uma vez)
Este passo cria o seu "botão de preenchimento automático" para economizar tempo diário.

1. No canto superior direito do GitHub, clique na sua foto de perfil > **Settings**.
2. No menu à esquerda, vá em **Code, Planning and automation** > **Saved replies**.
3. No campo **Title**, digite: `Padrão Daily Sprint`.
4. No campo **Body**, **copie e cole exatamente o conteúdo abaixo**:

```markdown
### 📅 Registro de Daily - Data: [DIGITE A DATA]
- **O que foi feito:**
- **Status das Issues:** (Ex: Trabalhando na #10, Finalizada a #11)
- **Impedimentos/Bloqueios:**
- **Decisões Técnicas:**
```

5. Clique no botão verde **Add saved reply**.

---

### 📅 ETAPA 2: Preparação da Sprint (Início do Ciclo)
**2.1 Criar as Labels (Etiquetas de Gestão)**
1. Na aba **Issues** > botão **Labels** > **New label**.
2. Crie as três etiquetas:
   `ceremony:daily` (Azul) | `ceremony:review` (Verde) | `tech:discussion` (Roxo).

**2.2 Criar a Milestone (O Prazo da Sprint)**
1. Em **Issues** > **Milestones** > **New milestone**.
2. **Title:** `Sprint 3`.
3. **Due Date:** 16/04/2026. Clique em **Create milestone**.

**2.3 Criar a Issue de Daily (O Diário da Equipe)**
1. **New Issue** > **Title:** `[DAILY] Sprint 3 - Registro Diário (02/04 a 16/04)`.
2. **Configuração Lateral Direita (Obrigatório):**
   - **Assignees:** Selecione toda a equipe.
   - **Labels:** `ceremony:daily`.
   - **Milestone:** `Sprint 3`.
   - **Projects:** Selecione o seu Kanban.
3. **Descrição (Copie e cole o texto abaixo):**
```text
Esta issue centraliza os registros para documentação e auditoria.
```
4. Clique em **Submit new issue**.

⚠️ **OBSERVAÇÃO (Fluxo das Tarefas):**

Após criar a Daily, todas as outras tarefas do projeto (que estarão no kanban) também devem ser criadas via **New Issue**, 

preenchendo Assignees, Milestone e Project.

 NÃO ADICIONE MAIS AS TAREFAS  DIGITANDO DIRETAMENTE NO KANBAN, porque criando através das issues elas ganharão o número (#) necessário (que permite o rastreamento) para que componham o relatório final. 

Quando você criar as tarefas na issue elas aparecerão automaticamente no Kankan após serem salvas e sua única ação manual será mudar as tarefas de coluna com exceção da coluna feito que será marcada assim que a issue for fechada. (explicação detalhada na etapa 3)

---

### 📦 ETAPA 3: Organizando e Movimentando o Kanban
1. **Organização Inicial:** Abra o seu Project (Kanban). Suas novas Issues estarão na coluna "No Status". Clique e arraste cada uma para a coluna "Fazer".
2. **Posicionamento da Daily:** Arraste a Issue `[DAILY] Sprint 3` para a coluna "Em andamento" e deixe-a lá até o fim da Sprint.
3. **Fluxo de Trabalho:** Conforme a equipe trabalhar, arraste os cards manualmente entre as colunas:
   **Fazer ➡️ Em andamento ➡️ Testando**.
4. **Finalização (Automática):** Quando uma tarefa estiver pronta e testada, abra a Issue dessa tarefa e clique no botão **Close issue**. O card no Kanban pulará sozinho para a coluna "Feito".

---

### 📝 ETAPA 4: Registro Diário e Execução (Todo dia)
1. **Como Responder:** Abra a Issue da Daily. Vá ao campo "Leave a comment" no final da página.
2. Clique no ícone do balão de fala (**Saved replies**) (ou use o atalho `Ctrl + .`) e selecione `Padrão Daily Sprint`.
3. Preencha os dados e clique em **Comment**. O GitHub gerará o selo de data/hora oficial.

---

### 🏁 ETAPA 5: Fechamento e PDF (Dia 16 de Abril)
1. **Coletar Entregas:** Vá em **Issues** > **Closed**, filtre pela Milestone `Sprint 3`. Selecione a lista de tarefas concluídas e copie (`Ctrl+C`).
2. **Criar a Review:** Crie uma **New Issue** chamada `[REVIEW] Sprint 3 - Relatório de Fechamento`.
3. **Lateral Direita:** Atribua à equipe, use Label `ceremony:review` e Milestone `Sprint 3`.
4. **No corpo da Issue:** Cole a lista de tarefas (o GitHub manterá os números # como links). Cite o número da Daily (Ex: Histórico na #4).
5. **Gerar PDF:** Na página da Review, pressione `Ctrl + P`.
   - **Destino:** Salvar como PDF.
   - **Mais definições:** Desmarque "Cabeçalhos/Rodapés" e marque "Gráficos de segundo plano".
6. **Encerrar:** Clique em **Close issue** na Review e em **Close** na Milestone `Sprint 3`.

---

### 📂 O que contém o seu PDF Final 

| Informação no PDF | De onde vem a informação? |
| :--- | :--- |
| **Prazos e Metas** | Milestone Sprint 3 |
| **Responsáveis** | Assignees da Issue de Review |
| **Trabalho Diário** | Comentários com data/hora na Issue de Daily |
| **Tarefas Entregues** | Lista de Issues fechadas (Closed) copiadas do Kanban |
| **Fluxo de Trabalho** | Movimentação histórica entre as colunas do Kanban |
| **Documento Final** | Issue de Review (que consolida todas as informações acima) |