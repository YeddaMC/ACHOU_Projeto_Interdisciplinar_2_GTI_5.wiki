## 3. 📝 Relatório de Revisão e Retrospectiva

### 3.1 Planejado vs. Realizado

* **Total de Tarefas Planejadas:** 8
* **Total de Tarefas Concluídas:** 8
* **Status:** 100% de conclusão da Sprint 7.


### 3.2 Síntese de Decisões Técnicas

* **Custom Hook para Viewport Responsiva:** Criação de um hook dedicado para interceptar dimensões de tela em tempo de execução e deslocar ícones sobrepostos da Navbar superior para o padrão Bottom Tab em telas menores.
* **Otimização de Grid baseada em IHC:** Alteração do layout de listagem de 3 para 4 colunas apoiada na **Lei de Hick** (que indica que a organização limpa reduz o tempo de tomada de decisão) e no **Princípio da Proximidade da Gestalt** (que dita que elementos próximos são percebidos como um grupo unificado), reduzindo a sobrecarga cognitiva e otimizando a velocidade de escaneabilidade visual do usuário na busca por anúncios.
* **Encapsulamento de Parâmetro `redirectTo`:** Ajuste na arquitetura do roteador nativo para salvar o estado da tela de origem, garantindo que o usuário retorne automaticamente ao anúncio após o fluxo de login/cadastro.
* **Vinculação Dinâmica de Tema (Dark Mode):** Substituição de variáveis cromáticas estáticas por tokens dinâmicos globais de estilo, corrigindo o contraste da tipografia nos cartões de filtro da tela inicial.


### 3.3 Análise Crítica: Dificuldades e Aprendizados

## 🟢 1. O que funcionou bem? 
**Aprendizados:**

* **Eficácia da Validação Cruzada:** A importância de delegar a execução dos testes planejados a terceiros da equipe para identificar falhas sutis de UX e contraste (Dark Mode) sem o viés do desenvolvedor original.

* **Engenharia de Soluções Ágeis:** Criação de componentes reutilizáveis (*custom hooks*) em tempo de execução para sanar problemas de usabilidade mantendo a integridade do cronograma final do MVP.

* **Estabilidade do Núcleo do Sistema:** Fora os 3 bugs pontuais de interface e fluxo mapeados, nenhum outro erro foi apontado.
---

## 🔴 2. O que podemos melhorar? 
**Dificuldades Encontradas:**

* **Validação Preventiva de Componentes Globais:** Detalhes de layout responsivo (como o acúmulo de ícones na navbar) e de estilização (baixo contraste no Dark Mode) deveriam ter sido pegos em simulações rápidas durante as sprints de desenvolvimento de interface, evitando que pequenos ajustes visuais ficassem acumulados para a sprint de aceitação final.

* **Mapeamento de Jornadas com Interrupção:** O bug do botão "Favoritar" esquecer a página de origem ocorreu porque focamos muito no "caminho feliz" (usuário já logado). Precisamos nos atentar mais aos fluxos alternativos onde o sistema exige uma ação intermediária (como autenticação) no meio da experiência do usuário.
Deveriamos ter incluido uma etapa de mapeamento de estados de navegação (*Return To*) na fase de refinamento técnico de qualquer história de usuário que envolvesse barreiras de autenticação.

* **Adaptações de Layout Multiplataforma:** O desafio de gerenciar o comportamento visual responsivo de componentes comuns que rodam simultaneamente no ambiente Web (Cloudflare) e Mobile.


