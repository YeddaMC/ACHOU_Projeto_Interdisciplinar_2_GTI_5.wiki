# FLUXO DO QUESTIONÁRIO (LÓGICA E CONTEÚDO FINAL)

## TELA 1: INÍCIO E CONSENTIMENTO
1.  **Título:** PESQUISA: PROJETO ACHOU!
2.  **Conteúdo:** [Texto: Termo de Consentimento Livre e Esclarecido. Objetivos, anonimato, etc.]
3.  **Pergunta:** Você concorda em participar?
    * ( ) Sim
    * ( ) Não


-> **Lógica de Fluxo:**
    * Se Sim -> TELA 2
    * Se Não -> TELA 4 (Fim)

## TELA 2: FILTRO DE PÚBLICO (SEGMENTAÇÃO)
1.  **Pergunta 1:** Qual é a sua relação com o Município de Pinhais?
    * ( ) Sou Empreendedor(a) (Negócio em Pinhais - produtos ou serviços).
    * ( ) Sou Consumidor(a) (Moro, Estudo ou Trabalho em Pinhais).
    * ( ) Nenhuma das opções.


-> **Lógica de Fluxo:**
    * Se Empreendedor(a) -> TELA 3A
    * Se Consumidor(a) -> TELA 3B
    * Se Nenhuma das opções -> TELA 4 (Fim)

***

## TELA 3A: QUESTIONÁRIO EMPREENDEDOR

### QNT (Sim/Não ou Escala 0-5)
**1.** Sua empresa usa algum aplicativo (ex: WhatsApp, Instagram) para se comunicar ou vender? ( )S / ( )N
**2.** Você acredita que o uso de Apps pode aumentar as vendas do seu negócio? [Escala 0-5]
**3.** Para o sucesso do seu negócio, é importante atrair e atender clientes que moram ou trabalham na sua região/bairro? [Escala 0-5]
**4.** O custo de implementação ou manutenção de soluções digitais (sites, etc.) é uma dificuldade para o seu negócio? [Escala 0-5]
**5.** O tempo médio de deslocamento (a pé ou bike) da maioria dos seus clientes até o seu negócio é de 15 minutos ou menos? ( )S / ( )N

### QLT (Sim/Não ou Escala 0-5)
*6.** Se houvesse uma ferramenta digital muito simples (fácil como o WhatsApp) você a usaria para se conectar com seus clientes locais? ( )S / ( )N
**7.** Você considera as plataformas de e commerce complexas? (contato com clientes/envios/pagamentos) [Escala 0-5]
**8.** Você acredita que a melhoria da experiência presencial (física) é tão importante quanto a venda online? [Escala 0-5]
**9.** Você considera que o atendimento personalizado (próximo e direto) é um diferencial do seu negócio? [Escala 0-5]
**10.** A fidelização de clientes que moram ou trabalham nas proximidades é importante para o crescimento do seu negócio? [Escala 0-5]

### MÚLTIPLA ESCOLHA (Marque até 3)
 **11.** Qual o seu maior desafio hoje em relação a vendas e divulgação para o público da sua região/bairro? (Por favor marque 3 opções)
    * [ ] Falta de tempo para gerenciar redes sociais/apps
    * [ ] Custo alto das plataformas de vendas/anúncios.
    * [ ] Complexidade das plataformas de vendas.
    * [ ] Dificuldade em atrair clientes da região próxima
    * [ ] Falta de conhecimento técnico (não sei como usar a tecnologia)
    * [ ] Concorrência com grandes empresas e e-commerces
    * [ ] Outro (Especifique): [Campo de Texto Curto]



-> **Lógica de Fluxo:**
    * Fim -> TELA 4

***

## TELA 3B: QUESTIONÁRIO CONSUMIDOR

### QNT (Sim/Não ou Escala 0-5)
**1.** Qual o seu nível de preferência por comprar e usar serviços próximos à sua casa/trabalho? [Escala 0-5]
**2.** Você usa o celular (WhatsApp/Redes) para se comunicar ou fazer pedidos ao comércio do bairro? ( )S / ( )N
**3.** No geral, você prefere fazer suas compras de forma PRESENCIAL (loja física) ou ONLINE (app/site)?
    * ( ) Presencial
    * ( ) Online
    * ( ) Indiferente
**4.** A espera pela entrega de compras feitas online é algo frustrante para você? [Escala 0-5]
**5.** Você já deixou de resolver uma situação cotidiana por não saber onde encontrar um produto/serviço próximo? ( )S / ( )N

### QLT (Sim/Não ou Escala 0-5)
**6.** Poder resolver suas necessidades no bairro (proximidade) gera para você economia de tempo ? [Escala 0-5]
**7.** A confiança no comerciante local e o atendimento personalizado influenciam sua decisão de comprar e voltar mais vezes? [Escala 0-5]
**8.** Para você, pesa mais na decisão de compra: o preço ou agilidade na resolução da sua necessidade?
    * ( ) Preço
    * ( ) Agilidade
**9.** Você valoriza serviços que ajudam a reduzir a poluição (menos carros circulando)? [Escala 0-5]
**10.** A facilidade de compra e acesso faria você comprar mais vezes no comércio do bairro? [Escala 0-5]

### MÚLTIPLA ESCOLHA (Marque até 3)
**11.** Quais fatores te fazem decidir por opções de comércio ou serviço próximos ao invés de longos deslocamentos ou compras online? (Marque no máximo 3 opções)
    * [ ] Economia de tempo e esforço
    * [ ] Economia de custos (combustível, passagem, estacionamento)
    * [ ] Atendimento e confiança pessoal (conhecer o dono/vendedor)
    * [ ] Agilidade (ter o produto/serviço na hora)
    * [ ] Poder ver e tocar o produto antes da compra
    * [ ] Possibilidade de fazer caminhadas ou andar de bicicleta
    * [ ] Outro (Especifique): [Campo de Texto Curto]



-> **Lógica de Fluxo:**
    * Fim -> TELA 4

***

## TELA 4: ENCERRAMENTO E AGRADECIMENTO
1.  **Título:** OBRIGADO PELA PARTICIPAÇÃO!
2.  **Conteúdo:** [Texto: Agradece e reforça a importancia da participação para o projeto ACHOU! (IFPR Pinhais).]
3.  **Ação:** [ENVIAR]