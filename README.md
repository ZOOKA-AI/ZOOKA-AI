<h1 align="center">ZOOKA AI</h1>

<p align="center"><strong>تقنية بإيمان، تقدّم بأخلاق</strong><br/>
<em>Founder &amp; product engineer, building AI products from the UAE 🇦🇪</em></p>

<p align="center">
  <a href="https://zooka-ai.com"><img src="https://img.shields.io/badge/Live-zooka--ai.com-2E86AB?style=for-the-badge" alt="Live product"></a>
  <a href="https://github.com/ZOOKA-AI/platform"><img src="https://img.shields.io/badge/Source-platform-0B1220?style=for-the-badge" alt="Platform repository"></a>
  <a href="https://x.com/zooka_ai"><img src="https://img.shields.io/badge/X-@zooka__ai-0B1220?style=for-the-badge" alt="X"></a>
  <a href="https://www.linkedin.com/company/zooka-ai/"><img src="https://img.shields.io/badge/LinkedIn-ZOOKA--AI-0B1220?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:info@zooka-ai.com"><img src="https://img.shields.io/badge/Work-info@zooka--ai.com-10D4FF?style=for-the-badge" alt="Email"></a>
</p>

<p align="center"><sub>Brand palette: <code>#2E86AB</code> · <code>#A23B72</code> · <code>#10D4FF</code> · <code>#0B1220</code> · <code>#F8F9FA</code></sub></p>

---

## Building

### ZOOKA-AI — the platform
One workspace for businesses that want AI to do the work, not just answer questions.
Chat, autonomous agents, workflow automation, integrations and a creative studio,
multi-workspace and multi-tenant from the database up.

| | |
|---|---|
| Live product | [zooka-ai.com](https://zooka-ai.com) |
| Source | [ZOOKA-AI/platform](https://github.com/ZOOKA-AI/platform) |
| Model access | AI Gateway, Groq, Google — provider-agnostic, self-hostable |
| Status | Running in production, billing in test mode, paid features gated |

### Zekr AI — Quran tafseer
An Arabic-first Quran reading and tafseer assistant that works offline.
Live at [zekr.by.zooka-ai.com](https://zekr.by.zooka-ai.com) ·
[zekr-ai-quran-tafseer](https://github.com/ZOOKA-AI/zekr-ai-quran-tafseer)

## Projects

Every repository in this account, with its status, dependencies and security state, is audited in
the **[ZOOKA-AI Project Registry](https://github.com/ZOOKA-AI/platform/blob/main/docs/PROJECT_REGISTRY.md)**.

| Project | Repository | Status | Live |
|---|---|---|---|
| ZOOKA-AI Platform | [platform](https://github.com/ZOOKA-AI/platform) | production | [zooka-ai.com](https://zooka-ai.com) · [platform.zooka-ai.com](https://platform.zooka-ai.com) |
| Zekr AI | [zekr-ai-quran-tafseer](https://github.com/ZOOKA-AI/zekr-ai-quran-tafseer) | production | [zekr.by.zooka-ai.com](https://zekr.by.zooka-ai.com) |
| AIS agent | [zooka-ais-agent](https://github.com/ZOOKA-AI/zooka-ais-agent) | experimental | [zooka-ais-agent.vercel.app](https://zooka-ais-agent.vercel.app) |
| Oval Factory ERP | [factory-erp-core](https://github.com/ZOOKA-AI/factory-erp-core) | experimental | — |

**Original work, not copies.** `platform` and `zekr-ai-quran-tafseer` are built here. Template
copies that earlier versions started from (`nextjs-ai-chatbot`, `nextjs-boilerplate`,
`nextjs-with-supabase`) are kept for reference only and are labelled as such in the registry, with
their original licences and attribution intact — `platform/NOTICE` records the Vercel AI Chatbot
provenance explicitly.

The architecture, and how the platform, its database, the automation layer and the satellite
products connect, is drawn in
[ARCHITECTURE_MAP.md](https://github.com/ZOOKA-AI/platform/blob/main/docs/ARCHITECTURE_MAP.md).

## Engineering

`TypeScript` · `Next.js` · `React` · `PostgreSQL` · `Drizzle` · `Supabase` · `Vercel`
`AI SDK` · `agents` · `MCP` · `n8n` · `GitHub Actions` · `Docker`

The interesting parts are not the frameworks:

- **Atomic quota reservation** — the monthly limit and the usage row are written in one
  transaction under a per-workspace lock, so concurrent runs cannot both pass the check.
- **Tenant isolation** — every query is scoped to a workspace; a request from one workspace
  cannot read another's resources, proven by test, not by convention.
- **Honest gating** — a capability that is not built or not enabled says so, in the UI and in
  the API response, instead of failing silently.

## What we care about

- Secure AI agents and least-privilege integrations
- Multi-tenant isolation by architecture
- Reliable automation over clever demos
- Production-grade infrastructure and honest status
- Privacy-conscious AI: no customer content leaving the workspace

## Upstream

This account also keeps two upstream forks for reference — [n8n-docs](https://github.com/ZOOKA-AI/n8n-docs)
and [supabase-swift](https://github.com/ZOOKA-AI/supabase-swift). They are someone else's work,
not ours, and they are not the product.

<div dir="rtl">

## بالعربية

**ZOOKA AI** منصّة واحدة تجمع المحادثة والوكلاء الأذكياء والأتمتة والاستوديو الإبداعي والتكاملات
وإدارة المؤسسات، مبنية لتُشغَّل على بنية تحتية تملكها.

- **ZOOKA-AI** — المنتج الأساسي، يعمل فعليًا على zooka-ai.com وplatform.zooka-ai.com.
- **Zekr AI** — مساعد لتفسير القرآن مع قراءة تعمل دون اتصال، يعمل على zekr.by.zooka-ai.com.
- **سجل المشاريع** — كل مستودع وحالته واعتمادياته وأمنه في
  [PROJECT_REGISTRY](https://github.com/ZOOKA-AI/platform/blob/main/docs/PROJECT_REGISTRY.md).

المبدأ: لا نعرض إلا ما يعمل، وما لم يُنجَز لا يُذكر.

</div>

## Work with us

Building an AI product, an integration, or an automation that has to run reliably?

- Website — https://zooka-ai.com
- Work enquiries — info@zooka-ai.com
- Issues and ideas — [open an issue](https://github.com/ZOOKA-AI/platform/issues)

<p align="center"><sub>© 2024–2026 ZOOKA AI</sub></p>
