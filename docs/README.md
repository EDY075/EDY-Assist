# Documentação — EDY Assist

Índice central da documentação organizada do **EDY Assist**:

## Guias de Execução e Integrações (`docs/`)

| Documento | Conteúdo |
| --- | --- |
| [Arquitetura](ARCHITECTURE.md) | Stack, Express + Prisma/SQLite, motor de linguagem natural e webhooks |
| [Configuração Local](LOCAL_SETUP.md) | Passo a passo de instalação local, variáveis e banco SQLite |
| [Início Rápido](guides/QUICKSTART.md) | Subida rápida com launchers em `scripts/launchers/` |
| [Integração WhatsApp](WHATSAPP_INTEGRATION.md) | Arquitetura de provedores (`mock`, Meta Cloud API, Twilio) |
| [Setup Meta Cloud API](guides/META_SETUP.md) | Configuração passo a passo de webhook e token da Meta |
| [Setup Twilio WhatsApp](guides/TWILIO_SETUP.md) | Configuração do sandbox/conta Twilio e túnel local |
| [Plano de QA e Testes](QA_TEST_PLAN.md) | Critérios de validação automatizada e manual |

## Relatórios de Evolução e Entrega (`docs/reports/`)

| Documento | Conteúdo |
| --- | --- |
| [Relatório de Release de Portfólio](PORTFOLIO_RELEASE_REPORT.md) | Checklist final da publicação de portfólio |
| [Relatório PWA Mobile](reports/SPRINT_PWA_MOBILE_REPORT.md) | Sprint de PWA offline, service worker e responsividade |
| [Relatório Mobile & Estudos](reports/SPRINT_MOBILE_STUDY_REPORT.md) | Sprint do módulo de trilhas, questões e revisão espaçada |
| [Próximos Passos](reports/NEXT_STEPS.md) | Melhorias planejadas fora do escopo da beta local |

## Launchers (`scripts/launchers/`)

| Script | Finalidade |
| --- | --- |
| [`scripts/launchers/start-dev.bat`](../scripts/launchers/start-dev.bat) | Prepara `.env`, Prisma/SQLite e inicia painel + API no Windows |
| [`scripts/launchers/start-mobile.bat`](../scripts/launchers/start-mobile.bat) | Prepara PWA local com acesso mobile |
| [`scripts/launchers/start-twilio-tunnel.bat`](../scripts/launchers/start-twilio-tunnel.bat) | Inicia túnel temporário para testes Twilio |
