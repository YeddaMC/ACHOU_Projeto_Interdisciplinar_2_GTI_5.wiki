# Wireframe: Fluxo do Formulário de Pesquisa (ASCII Markdown Otimizado)

# 1. Fluxo Comum (Telas 1, 2, 4)

#### **Tela 1: Início e Consentimento**
+----------------------------------------+
|                                        |
|        PESQUISA: PROJETO ACHOU!        |
|                                        |
|  [Texto: Termo de Consentimento Livre  |
|   e Esclarecido ]                      |
|  [Objetivos, anonimato, etc.]          |
|                                        |
|  Você concorda em participar?          |
|  ( ) Sim  ( ) Não                      |
|                                        |
|     +----------------------------+     |
|     |         CONTINUAR          |     | 
|     +----------------------------+     |
|                                        |
+----------------------------------------+

(Se Sim -> TELA 2 | Se Não -> TELA 4 -fim)


#### **Tela 2: Filtro de Público (Segmentação)**
+----------------------------------------+
|                                        |
|  1. Qual é a sua relação com o         |
|     Município de Pinhais?              |
|                                        |
|  ( ) Sou Empreendedor(a) (Negócio em   |
|      Pinhais - produtos ou serviços).  |
|  ( ) Sou Consumidor(a) (Moro, Estudo   |
|      ou Trabalho em Pinhais).          |
|  ( ) Nenhuma das opções.               |
|                                        |
|                                        |
|     +----------------------------+     |
|     |         AVANÇAR            |     | 
|     +----------------------------+     |
|                                        |
+----------------------------------------+

(Empreendedor -> TELA 3A | Consumidor -> TELA 3B | Nenhuma -> TELA 4 - fim)

# 2. Fluxo Questionários (Telas 3A, 3B)

#### **Tela 3A: Questionário Empreendedor**

*(Mantido inalterado conforme a sua última revisão)*

+----------------------------------------+
|                                        |
|      QUESTIONÁRIO: EMPREENDEDOR        |
|                                        |
| --- QNT (Sim/Não ou Escala 0-5) -------|
| 2. Sua empresa usa algum aplicativo    |
|    (ex: WhatsApp, Instagram) para      |
|    se comunicar ou vender?
| ( )S / ( )N |

| 3. Você acredita que o uso de Apps pode |
|    aumentar as vendas do seu negócio?   |
| [Escala 0-5]       
                    
| 4. Para o sucesso do seu negócio, é    |
|    importante atrair e atender clientes|
|    que moram ou trabalham na sua       |
|    região/bairro? [Escala 0-5]  
|      
| 5. O custo de implementação ou         |
|    manutenção de soluções digitais     |
|    (sites, etc.) é uma dificuldade
|     para o seu negócio?
 [Escala 0-5]|

| 6. O tempo médio de deslocamento (a    |
|    pé ou bike) da maioria dos seus     |
|    clientes até o seu negócio é de 15  |
|    minutos ou menos? ( )S / ( )N       |
|                                        |
| ---- QLT (Sim/Não ou Escala 0-5) -------|
| 7. Se houvesse uma ferramenta digital  |
|    muito simples (fácil como o WhatsApp)|
|    você a usaria para se conectar com  |
|    seus clientes locais? ( )S / ( )N 
  |
| 8. A falta de tempo ou de conhecimento |
|    técnico é a principal dificuldade   |
|    para o seu negócio usar mais tecnologia?|
| [Escala 0-5]  
                         |
| 9. Você acredita que a melhoria da     |
|    experiência presencial (física)     |
|    é tão importante quanto a venda online?|
| [Escala 0-5]    
                       |
| 10. Você considera que o atendimento   |
|     personalizado (próximo e direto)   |
|     é um diferencial do seu negócio?|
| [Escala 0-5]   
                        |
| 11. A fidelização de clientes          |
|     recorrentes da região próxima é    |
|     crucial para o crescimento do seu negócio?|
| [Escala 0-5]                           |
|                                        |
| --- ABERTA (Palavras-Chave) ------------|
| 12. Qual o seu MAIOR DESAFIO hoje em   |
|     relação a vendas e divulgação para |
|     o público da sua região/bairro?    |
| [Campo de Texto Livre]                 |
|                                        |
|     +----------------------------+     |
|     |   ENVIAR E FINALIZAR       |     | 
|     +----------------------------+     |
+----------------------------------------+

(-> TELA 4 - fim)

#### **Tela 3B: Questionário Consumidor (FINALIZADO)**

*(10 Fechadas: 5 Quant. (Quantitativas) e 5 Qual. (Qualitativas) 
+ 1 Aberta para captação de palavras chave)*

+----------------------------------------+
|                                        |
|      QUESTIONÁRIO: CONSUMIDOR          |
|                                        |
| --- QNT (Sim/Não ou Escala 0-5) -------|
| 2. Qual o seu nível de preferência por |
|    comprar e usar serviços PRÓXIMOS à  |
|    sua casa/trabalho? [Escala 0-5]     |
| 3. Você usa o celular (WhatsApp/Redes) |
|    para se comunicar ou fazer pedidos  |
|    ao comércio do bairro? ( )S / ( )N  |
| 4. No geral, você prefere fazer suas   |
|    compras de forma PRESENCIAL (loja   |
|    física) ou ONLINE (app/site)?       |
|    ( ) Presencial ( ) Online ( ) Indiferente |
| 5. A espera pela entrega de compras    |
|    feitas online é algo frustrante para|
|    você? [Escala 0-5]                  |
| 6. Você já deixou de resolver uma      |
|    situação cotidiana por não saber    |
|    onde encontrar um produto/serviço   |
|    próximo? ( )S / ( )N                |
|                                        |
| ---- QLT (Sim/Não ou Escala 0-5) -------|
| 7. Poder resolver suas necessidades no |
|    bairro (proximidade) gera para você |
|    economia de TEMPO e ESFORÇO? [Escala 0-5]|
| 8. A CONFIANÇA no comerciante local e o|
|    ATENDIMENTO personalizado influenciam|
|    sua decisão de comprar e voltar mais|
|    vezes? [Escala 0-5]                 |
| 9. Para você, pesa mais na decisão de  |
|    compra: o PREÇO OU a AGILIDADE/     |
|    QUALIDADE do serviço/atendimento?   |
|    ( ) Preço ( ) Agilidade/Qualidade/Atendimento|
| 10. Você valoriza serviços que ajudam a|
|     reduzir a poluição (menos carros   |
|     circulando)? [Escala 0-5]          |
| 11. A facilidade de compra e           |
|     comunicação (como via WhatsApp)    |
|     faria você COMPRAR MAIS vezes no   |
|     comércio do bairro? [Escala 0-5]   |
|                                        |
| --- ABERTA (Palavras-Chave) ------------|
| 12. Sua MAIOR NECESSIDADE de produto ou|
|     serviço que não é bem atendida no  |
|     seu bairro:                        |
| [Campo de Texto Livre]                 |
|                                        |
|     +----------------------------+     |
|     |   ENVIAR E FINALIZAR       |     | 
|     +----------------------------+     |
+----------------------------------------+

(-> TELA 4- FIM)

# 3. Encerramento

#### **Tela 4: Encerramento e Agradecimento**
+----------------------------------------+
|                                        |
|                                        |
|      OBRIGADO PELA PARTICIPAÇÃO!       |
|                                        |
| [Texto:Agradece e reforça a importancia|
| da participação para o projeto ACHOU!  |
| (IFPR Pinhais).]                       |
|                                        |
|                                        |
|     +----------------------------+     |
|     |           SAIR             |     |
|     +----------------------------+     |
|                                        |
+----------------------------------------+