### MATRIZ DE RISCOS COMPLETA - ACHOU! v2.0

| ID | Risco (Técnico e Prático) | Tipo | Impacto | Prob. | Resposta (Plano de Ação) |
|:---:|:---|:---:|:---:|:---:|:---|
| 01 | **Falha na sincronização Firebase** (Dados não atualizam na hora) | Técnico | Alto | 30% | Cache local e retry automático (Salvar no celular e tentar novamente) |
| 02 | **Geolocalização imprecisa** (GPS mostrar lugar errado) | Técnico | Alto | 40% | Validação de coordenadas e fallback (Permitir digitar endereço) |
| 03 | **Performance deficiente em 3G** (App lento em internet ruim) | Técnico | Alto | 25% | Otimização de queries, lazy loading e compressão de imagens |
| 04 | **Integração WhatsApp instável** (Botão não abrir o chat) | Técnico | Médio | 20% | Fallback para URL padrão e testes em múltiplos dispositivos |
| 05 | **Falha no upload/Cloudinary** (Erro ao enviar fotos dos anúncios) | Técnico | Médio | 15% | Retry automático e validação de formato/tamanho pré-upload |
| 06 | **Bugs em Firestore.rules** (Sistema bloquear usuários legítimos) | Técnico | Alto | 35% | Testes unitários rigorosos e revisão de código antes do deploy |
| 07 | **Problemas no Modo Claro/Escuro** (Interface com erro visual) | Técnico | Baixo | 10% | Testes de contraste e validação de temas em diferentes telas |
| 08 | **Baixa adesão aos planos Premium** (Lojistas não pagarem) | Negócio | Alto | 60% | Marketing direcionado e oferta de Trials (Período de teste grátis) |
| 09 | **Falta de massa crítica** (Poucos anúncios por cidade/bairro) | Negócio | Alto | 50% | Programa de incentivos e parcerias com associações comerciais |
| 10 | **Concorrência de gigantes** (Google Maps, iFood) | Negócio | Alto | 70% | Diferenciação por hiperlocalismo, UX simples e taxa zero |
| 11 | **Denúncias maliciosas/Spam** (Ataques entre usuários/lojas) | Negócio | Médio | 45% | Sistema de reputação e limite de denúncias por usuário |
| 12 | **Insuficiência de moderadores** (Falta de gente para analisar ads) | Negócio | Médio | 40% | Automação de filtros iniciais e crowdsourcing (ajuda da comunidade) |
| 13 | **Dificuldade em monetização** (Modelo de negócio não sustentar) | Negócio | Alto | 55% | Diversificar: planos + anúncios patrocinados + comissão de leads |
| 14 | **Rejeição do modelo freemium** (Empreendedor não ver valor) | Negócio | Médio | 35% | Comunicação clara de benefícios e suporte dedicado ao parceiro |
| 15 | **Vazamento de dados pessoais** (Falha de segurança em CPF/Tel) | Técnico | Alto | 10% | Criptografia, auditoria de segurança e compliance total com a LGPD |
| 16 | **Delay no deploy/CI-CD** (Atraso na publicação de atualizações) | Técnico | Médio | 25% | Automação de testes e uso de Staging Environment (Ambiente de teste) |
| 17 | **Churn por interface confusa** (Usuário desistir por ser difícil) | Negócio | Médio | 30% | Testes de usabilidade (A/B testing) e Onboarding (Guia de boas-vindas) |
| 18 | **Indisponibilidade Firebase/Outage** (Servidor do Google cair) | Técnico | Alto | 5% | Fallback offline, redundância de dados e monitoramento 24/7 |

