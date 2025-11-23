# Estado da Arte — Focado em Mobile (React Native + Firebase)

Objetivo: fornecer um one‑pager focado exclusivamente no stack móvel futuro (React Native + Firebase), com notas práticas e um checklist técnico para migrar o protótipo para um MVP móvel.

Principais pontos (foco mobile)

- Arquitetura recomendada:
  - Cliente: **React Native** (Expo para MVP rápido ou React Native CLI para controle nativo). Use React Navigation; escolha entre Context API ou Zustand para estado.
  - Plataforma: **Firebase** (Authentication, Firestore, Storage, Cloud Functions, Cloud Logging).
  - Complementos: serviços de geocoding (Mapbox/Google) e, para buscas geoespaciais em escala, um serviço auxiliar com PostGIS ou Algolia.

- Autenticação:
  - **Firebase Auth**: e‑mail/senha com verificação por e‑mail; Phone Auth (SMS) para 2FA opcional.
  - Gravar no Firestore o timestamp e a versão dos termos aceitos para conformidade LGPD.

- Dados e buscas geoespaciais:
  - **Firestore** é adequado para MVP; use **GeoFirestore/Geofire** (geohash) para buscas por raio.
  - Para casos de alta escala ou necessidades de precisão, mantenha um serviço auxiliar com **PostGIS** e exponha endpoints especializados.

- Uploads e mídia:
  - **Firebase Storage** + **Cloud Functions** para gerar thumbnails, compressão e conversão (WebP).
  - Usar URLs assinadas/seguras e CDN para servir imagens.

- Cloud Functions:
  - Responsáveis por geocoding (CEP → lat/lon), processamento de imagem, exclusão definitiva (apagar Storage + documentos) e integrações externas.

- Segurança (regras):
  - Definir **Security Rules** estritas para Firestore e Storage (propriedade, validação de campos, limites de upload).

- Auditoria e conformidade:
  - Habilitar **Cloud Logging** e manter registros de operações sensíveis; documentar procedimento para requisições legais.

- Custos e limites:
  - Monitorar leituras/escritas no Firestore, invocações de Functions e Storage egress; otimizar com caching, paginação e limites por usuário.

Checklist técnico (MVP React Native + Firebase)

Prioridade: P0 = essencial, P1 = alta, P2 = média, P3 = baixa.

P0 — Essenciais para MVP

1. Inicializar projeto React Native (Expo ou RN CLI) + infra básica
   - Configurar navegação, theming, lint e CI básico.
   - Estimativa: 8–16 horas

2. Configurar projeto Firebase
   - Criar projeto, habilitar Auth, Firestore, Storage, Functions e Logging.
   - Estimativa: 2–4 horas

3. Implementar Auth (Firebase Auth)
   - E‑mail/senha com verificação por e‑mail; fluxo de recuperação de senha; Phone Auth opcional.
   - Estimativa: 8–16 horas

4. Definir modelagem mínima em Firestore
   - Collections: users, businesses, favorites, audits; definir índices necessários.
   - Estimativa: 4–8 horas

5. Uploads de imagens (Firebase Storage) + Cloud Function para thumbs
   - Upload com preview no cliente, progress e trigger para gerar variantes.
   - Estimativa: 8–12 horas

6. Regras de segurança (Firestore + Storage Rules)
   - Testes e validação de regras para proteger dados e uploads.
   - Estimativa: 6–10 horas

7. Buscas por proximidade (GeoFirestore / Geofire)
   - Implementar indexação via geohash e consultas por raio no Firestore.
   - Estimativa: 8–16 horas

P1 — Alto impacto

8. Cloud Functions estratégicas
   - Geocoding de CEP/endereço, processamento de imagens, rotina de exclusão completa.
   - Estimativa: 12–24 horas

9. Endpoint/processo de exclusão (LGPD)
   - Função que apague Storage e documentos, registre auditoria e confirme exclusão ao usuário.
   - Estimativa: 6–12 horas

10. Monitoramento e alertas
    - Cloud Logging, alertas de custo e erros críticos.
    - Estimativa: 4–8 horas

P2 — Médio prazo

11. Backups e exportação de dados
    - Automatizar exportação do Firestore e backups de Storage.
    - Estimativa: 4–8 horas

12. Testes (unitários + E2E)
    - Cobertura para fluxos críticos: login, criar/anunciar, excluir conta.
    - Estimativa: 12–24 horas

P3 — Otimizações

13. Otimizações de custo e performance
    - Compressão, caching, limitar leituras repetidas, otimizar regras de consulta.
    - Estimativa: 8–16 horas

14. Documentação e políticas internas
    - Documentar processos legais, retenção e auditoria.
    - Estimativa: 4–8 horas


