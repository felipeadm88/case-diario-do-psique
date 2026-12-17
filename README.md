# Case — Diário do Psique: app e site para pacientes

**Produtos:** [app.diariodopsique.com.br](https://app.diariodopsique.com.br) (PWA em produção) ·
[Google Play](https://play.google.com/store/apps/details?id=inteligencia.emocional.diario.meditacao) (app Android) ·
[diariodopsique.com.br](https://diariodopsique.com.br) (site)

> **Case de portfólio.** Produto em produção com código proprietário privado.
> Este repositório documenta o problema, as decisões técnicas e o processo de
> release — sem código-fonte, sem segredos e sem dados de usuários.

---

## O problema

Pessoa em crise não baixa app com cadastro pesado nem lê manual. O Diário do
Psique é o "espaço privado para se ouvir": check-in emocional, escrita guiada,
tarefas terapêuticas e acompanhamento no tempo — para quem está em terapia com
um profissional do PsiqueFlow (com compartilhamento sob consentimento) ou
buscando se escutar sozinho. Público: maiores de 18 anos; o app não substitui
atendimento nem oferece diagnóstico (dito na própria interface).

## Stack

- **Angular 21 + Ionic 9** (SPA) · **Angular Service Worker** → PWA
- **Capacitor 8** → app Android (AAB assinado na Play Store) — mesmo build em `www/browser/`
- **Firebase Auth** + **Realtime Database** (sync de diário/rituais com retry)
- **Backend PsiqueFlow** (`/api/mobile/v1/*`, Bearer JWT do Firebase, timeout 8s)
- **Stripe Checkout** (web) + **Google Play Billing** (nativo) com verificação server-side
- **Cloudflare Pages** via `wrangler` de versão fixa · **Vitest** + **Playwright** (E2E)
- Runtime **pinado**: Node `24.18.1` / npm `11.16.0` validados em tempo de release

## Módulos principais

Check-in emocional (catálogo de emoções) · escrita/reflexão guiada · tarefas
terapêuticas · rituais de começo/fim de dia · Desafio de 10 semanas (Premium) ·
linha do tempo e resultados ("como suas emoções mudam") · vínculo com
profissional via PsiqueFlow com consentimento explícito · assinatura Premium
(mensal/anual) · exclusão de conta e central de privacidade.

## Decisões técnicas

1. **PWA + app nativo de um build só.** As telas e regras são compartilhadas
   entre PWA e Capacitor; a validação cobre viewport de telefone, Android via
   Capacitor e PWA. Um bug de produto aparece uma vez, não dois.

2. **CORS é contrato de release, não detalhe.** Bug real: compra no Android
   1.6.18 falhava porque o WebView usa origem `capacitor://localhost` e a
   lista de origens permitidas do backend não a incluía. Corrigido só na
   config do backend (`DIARIO_ALLOWED_ORIGINS`), sem tocar em PWA/APK/banco —
   e documentado como caso de estudo.

3. **Release reproduzível com runtime pinado.** `release:pwa:check` aborta se
   Node/npm não baterem, exige worktree limpa de `origin/master`, `npm ci`
   isolado, testes, typecheck, lint (aviso), build e artefato presente →
   `READY FOR PWA DEPLOY`. Deploy registra o SHA do commit (`--commit-hash`);
   verificação pós-deploy bate HTTP real: `/`, `/ngsw-worker.js` e rota SPA.

4. **Segredos nunca no Git.** Keystore, `google-services.json` e credenciais
   Firebase só via payload cifrado em backup; a config de produção é injetada
   em runtime (`diario-runtime.js`) com aviso explícito no próprio código.

5. **Design system como gate.** Teste `visual-token-guard` reprova valores
   literais de estilo (ex.: `border-radius: 999px`) — badges usam tokens.

6. **Motion com intenção de produto.** Motion é camada de apresentação, nunca
   depende de negócio ou persistência — e não serve para urgência, pressão,
   competição ou recompensa aleatória (produto de saúde mental).

7. **Migração do app legado sem surpresa.** Camada de leitura/normalização com
   dry-run; registros fora do plano de leitura são rejeitados explicitamente.

## Release e verificação

- **PWA:** `release:pwa:check` → `READY FOR PWA DEPLOY` → `deploy:pwa`
  (wrangler fixado, projeto `diario-do-psique-app`, SHA do commit) → `verify:pwa`
  (checagem HTTP real de produção). Worktree de release dedicado (`C:\ddp-release-pwa`)
  com cache npm próprio.
- **Android:** checklist de 10 passos (`versionCode` sempre maior, testes +
  typecheck, build + `cap:sync`, `bundleRelease`/`assembleRelease`, verificação
  de assinatura/versão antes do upload, registro do release, push no repo
  exclusivo, envio do AAB do commit registrado, status real da Play registrado —
  "upload concluído ≠ publicação concluída").
- **E2E Playwright** (`e2e/`, 12 specs): free com/sem login, CRUD de diário e
  conteúdo, navegação, paywall/premium, isolamento Firebase, offline, paridade
  visual.

## Como o uso é medido

Certificação de release com **146 testes PASS** (39 arquivos), typecheck e
build, e `verify:pwa` = PASS em produção; `npm audit` sem Critical/High.
Métricas de usuários/downloads: não documentado nos repositórios.

## Arquitetura em um parágrafo

SPA Angular + Ionic empacotada como PWA (Angular Service Worker) no Cloudflare
Pages e, do mesmo build, como app Android via Capacitor (AAB na Play Store).
Persistência local em repositórios de domínio com sync para Firebase Realtime
Database e autenticação Firebase (web + plugin nativo), leitura sem login para
registros próprios. Um gateway HTTP conversa com o backend PsiqueFlow usando
Bearer JWT do Firebase para perfil, diário e validação server-side de compras;
monetização com Stripe Checkout (web) e Google Play Billing (nativo) sobre
entitlements/assinaturas. Há camada de migração do app legado e consentimento
para vínculo paciente–profissional via PsiqueFlow.

## Galeria

| | |
|---|---|
| ![Home - como você está hoje](docs/prints/app-home.png) | ![Emoções - termômetro emocional](docs/prints/app-emocoes.png) |
| ![Meu diário](docs/prints/app-diario.png) | ![Escrita - práticas guiadas](docs/prints/app-escrita.png) |
| ![Menu](docs/prints/app-menu.png) | ![Rituais](docs/prints/app-rituais.png) |
| ![Resultados](docs/prints/app-resultados.png) | ![Onboarding](docs/prints/app-onboarding.png) |
| ![Paywall Premium](docs/prints/app-paywall-premium.png) | ![Tarefas do profissional](docs/prints/app-tarefas.png) |

## Outros cases do portfólio

- [Case — NexoFlow](https://github.com/felipeadm88/case-nexoflow) — SaaS de gestão estratégica e de processos (com código aberto neste repo)
- [Case — PsiqueFlow](https://github.com/felipeadm88/case-psiqueflow)
- [Case — Cria Sales Agent](https://github.com/felipeadm88/case-cria-sales-agent)
