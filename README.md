# Diário do Psique — app e site para quem está em terapia

[app.diariodopsique.com.br](https://app.diariodopsique.com.br) (PWA) ·
[Google Play](https://play.google.com/store/apps/details?id=inteligencia.emocional.diario.meditacao) (Android) ·
[diariodopsique.com.br](https://diariodopsique.com.br) (site)

## O que é

Um app para pacientes — "um espaço privado para se ouvir": check-in emocional
diário ("dê nome ao que sente"), escrita guiada por perguntas, tarefas passadas
pelo terapeuta, rituais de começo/fim de dia e uma linha do tempo de como as
emoções mudam ao longo do tempo. Quem está em terapia com um profissional que
usa o PsiqueFlow pode compartilhar emoções, diário e tarefas com ele — só com
consentimento explícito. O app é para maiores de 18 anos e não substitui
atendimento nem faz diagnóstico; isso está dito na própria interface.

## Por quê

Entre uma sessão e outra, o paciente perde o fio: o que sentiu, o que pensou,
o que o terapeuta pediu para observar. O Diário mantém esse fio fora da
sessão, em linguagem simples e poucos passos por tela — pensado para quem
acessa em momento vulnerável. Por isso abre direto no navegador (PWA, sem
instalar nada nem cadastro pesado) e também existe como app na Play Store,
para quem prefere ter o ícone na tela inicial. Privacidade é o ponto de
partida: os registros são da pessoa; compartilhar com o terapeuta é uma
escolha dela, revogável quando quiser.

## Como

**Um produto, dois jeitos de abrir.** O mesmo código gera a versão web (PWA)
e o app Android. Uma correção vale para os dois, e o comportamento é testado
nos dois ambientes — nada de "funciona no site, quebra no app".

**Privado por padrão, compartilhado por consentimento.** Conta individual
(Firebase), registros sincronizados de forma segura, e leitura dos próprios
registros sem depender de assinatura. O compartilhamento com o profissional
acontece só dentro do PsiqueFlow do terapeuta e só com o que o paciente
liberar.

**Pagamento em dois trilhos.** Na web, assinatura via Stripe (Checkout); no
Android, assinatura pela Google Play, sempre confirmada no servidor — o app
não confia só na tela do celular. Um bug real ensinou isso: uma falha de
compra era configuração do servidor, não do app, e foi corrigida sem tocar no
aplicativo publicado.

**Publicar com rede de segurança.** Antes de ir ao ar: testes automatizados
(146 na certificação de release), checagem de tipos e build; depois do
deploy, verificação no endereço real (a página carrega, o modo offline existe
e a rota principal responde). No Android, checklist próprio de versão,
assinatura e envio — "upload concluído" não conta como "publicado".

## Com o que

- **App:** Angular + Ionic gerando PWA (web) e app Android via Capacitor
- **Login e sincronização:** Firebase Auth + Realtime Database
- **Backend:** API do PsiqueFlow (`/api/mobile/v1`) — perfil, diário e validação de compras
- **Pagamentos:** Stripe (web) e Google Play Billing (Android)
- **Hospedagem:** Cloudflare Pages
- **Qualidade:** Vitest + Playwright (E2E), ESLint, TypeScript

## Resultado

Em produção nos três endereços acima; app Android publicado na Play Store e
PWA verificada no ar a cada release. O uso é medido com Google Analytics 4:
visitas e uso, engajamento, funil de entrada a retorno e coortes de retenção
— quem entrou em cada período continua usando? Números de usuários/downloads
não são divulgados neste case; o que se pode afirmar sem inventar: 146 testes
de release passando, `npm audit` sem vulnerabilidades críticas ou altas, e
verificação de produção executada a cada publicação.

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
