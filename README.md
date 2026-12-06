<p align="center">
  <img src="docs/assets/edy-assist-banner.png" alt="EDY Assist — rotina, estudos, foco e lembretes" width="100%">
</p>

<p align="center">
  <img alt="Node.js 20.19+" src="https://img.shields.io/badge/Node.js-20.19%2B-339933?style=flat-square&logo=node.js&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react&logoColor=white">
  <img alt="TypeScript 5" src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Prisma + SQLite" src="https://img.shields.io/badge/SQLite-Prisma-0F80CC?style=flat-square&logo=sqlite&logoColor=white">
  <img alt="PWA Installable" src="https://img.shields.io/badge/PWA-installable-5A0FC8?style=flat-square">
  <img alt="Vitest CI" src="https://img.shields.io/badge/Vitest-CI%20OK-2EA44F?style=flat-square">
</p>

<p align="center">
  <a href="#demonstração">Demonstração</a> ·
  <a href="#galeria">Galeria</a> ·
  <a href="#arquitetura-e-fluxo">Arquitetura e fluxo</a> ·
  <a href="#como-executar">Como executar</a> ·
  <a href="docs/README.md">Documentação</a>
</p>

---

# EDY Assist

Assistente pessoal **mobile-first** em português para rotina, estudos, sessões de foco e lembretes, com PWA instalável, revisões espaçadas e integração opcional com WhatsApp.

> **Beta de portfólio:** o modo local funciona 100% sem credenciais usando base demonstrativa isolada (`npm run demo:seed`). Integrações com Meta Cloud API e Twilio permanecem opcionais.

---

## Demonstração

### Vídeo de apresentação

https://github.com/user-attachments/assets/a7af6347-bd9a-4434-b068-e0f83254fd05

### Interface em movimento

<p align="center">
  <img src="docs/assets/edy-assist-demo.gif" alt="Demonstração do EDY Assist com dados fictícios" width="880">
</p>

---

## Galeria

<table>
  <tr>
    <td width="33%"><strong>Hoje (Mobile)</strong><br><img src="docs/assets/edy-assist-today-mobile.png" alt="Hoje em viewport mobile"></td>
    <td width="33%"><strong>Assistente em PT-BR</strong><br><img src="docs/assets/edy-assist-assistant.png" alt="Assistente com conversa fictícia"></td>
    <td width="33%"><strong>Central de Estudos</strong><br><img src="docs/assets/edy-assist-studies.png" alt="Central de estudos com dados fictícios"></td>
  </tr>
</table>

<p align="center">
  <img src="docs/assets/edy-assist-oled.png" alt="Configurações no tema OLED Black" width="880">
</p>

<sub>As capturas usam exclusivamente a base sintética criada por <code>npm run demo:seed</code>. Nenhum banco pessoal ou número real foi utilizado.</sub>

---

## Arquitetura e fluxo

```mermaid
flowchart LR
  PWA["PWA React 19 + Vite (apps/web)"] -- "/api (REST)" --> API["Express + Helmet + Zod (server/)"]
  SIM["Simulador Local"] --> ENG["Motor de Domínio & NLU PT-BR"]
  META["Webhook Meta Cloud API"] --> ENG
  TWL["Webhook Twilio WhatsApp"] --> ENG
  API --> ENG
  ENG --> PRISMA["Prisma Client 7 + Better-SQLite3"]
  PRISMA --> DB[("SQLite Local (.demo / dev.db)")]
  ENG --> MODS["Agenda · Foco · Estudos · Revisão 1/3/7/15/30d"]
```

**Fluxo unificado:** Mensagens da interface web, simulador local e webhooks externos convergem no mesmo motor em português com idempotência por ID externo e persistência em SQLite.

---

## Estrutura organizada do projeto

| Pasta | Responsabilidade |
| --- | --- |
| `apps/web/` | Frontend React 19 + Vite, PWA (manifest/SW/offline), Motion, Recharts e 4 temas escuros |
| `server/` | API Express, validação Zod, simulador local e webhooks WhatsApp (`mock`, Meta, Twilio) |
| `prisma/` | Schema, migrations SQL e seed demonstrativo isolado (`demo:seed`) |
| `scripts/` | Automação de build, túneis mobile e launchers Windows em [`scripts/launchers/`](scripts/launchers/start-dev.bat) |
| `docs/` | Guias, arquitetura, relatórios de sprint, plano de QA e mídia visual |
| `tests/` | Suíte automatizada com Vitest e Supertest |

---

## Principais destaques

- **Rotina & Foco:** tela *Hoje* com atrasos, concluídos, sessões de foco e lembretes recorrentes (concluir, adiar, cancelar).
- **Estudos & Revisão Espaçada:** trilhas, questões, taxa de acerto, metas semanais e revisões automáticas em `1`, `3`, `7`, `15` e `30` dias.
- **Assistente em Português:** interpretação de comandos com histórico persistente e confirmação de ambiguidades.
- **4 Temas Escuros:** *Obsidian*, *Midnight Blue*, *Graphite* e *OLED Black*.

---

## Como executar

```powershell
git clone https://github.com/EDY075/EDY-Assist.git
Set-Location EDY-Assist
Copy-Item .env.example .env
npm ci
npm run prisma:generate
npm run db:init
npm run db:seed
npm run dev
```

Ou no Windows via launcher em 1 clique: [`scripts/launchers/start-dev.bat`](scripts/launchers/start-dev.bat) (e [`scripts/launchers/start-mobile.bat`](scripts/launchers/start-mobile.bat) para PWA móvel).

- **Painel:** `http://127.0.0.1:5173` · **API:** `http://127.0.0.1:3333/api/health`
- **Base demonstrativa isolada:** `npm run prisma:generate && npm run demo:seed` (grava apenas em `.demo/edy-assist-demo.db`)
- **Qualidade:** `npm run typecheck && npm test && npm run build`

---

## Documentação organizada

| Documento | O que você encontra |
| --- | --- |
| [docs/README.md](docs/README.md) | Índice central dos guias, relatórios e launchers |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Arquitetura Express + Prisma + PWA |
| [docs/LOCAL_SETUP.md](docs/LOCAL_SETUP.md) | Instalação detalhada e variáveis de ambiente |
| [docs/guides/QUICKSTART.md](docs/guides/QUICKSTART.md) | Guia rápido de execução local |
| [docs/WHATSAPP_INTEGRATION.md](docs/WHATSAPP_INTEGRATION.md) | Visão consolidada + [Meta](docs/guides/META_SETUP.md) e [Twilio](docs/guides/TWILIO_SETUP.md) |
| [docs/QA_TEST_PLAN.md](docs/QA_TEST_PLAN.md) | Plano de QA e validação automatizada |
| [docs/reports/NEXT_STEPS.md](docs/reports/NEXT_STEPS.md) | Próximos passos e limitações conhecidas |
| [SECURITY.md](SECURITY.md) · [CONTRIBUTING.md](CONTRIBUTING.md) · [CHANGELOG.md](CHANGELOG.md) | Política de segurança, contribuição e histórico |

---

**Edmilson Gomes** — [GitHub @EDY075](https://github.com/EDY075)
