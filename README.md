<h1 align="center">ZOOKA AI</h1>

<p align="center"><strong>تقنية بإيمان، تقدّم بأخلاق</strong><br/>
<em>An Arabic and English AI workspace for businesses, built in the UAE 🇦🇪</em></p>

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
Businesses use ZOOKA AI for chat, documents and projects. Each workspace can
also use the agents, integrations and studio tools enabled for its plan.

| | |
|---|---|
| Live product | [zooka-ai.com](https://zooka-ai.com) |
| Source | [ZOOKA-AI/platform](https://github.com/ZOOKA-AI/platform) |
| Plans | [Current plans and pricing](https://zooka-ai.com/pricing) |
| Data handling | [How ZOOKA AI processes messages and connected account data](https://zooka-ai.com/privacy) |

### Zekr AI — Quran tafseer
An Arabic-first Quran reading and tafseer assistant that works offline.
Live at [zekr.by.zooka-ai.com](https://zekr.by.zooka-ai.com) ·
[zekr-ai-quran-tafseer](https://github.com/ZOOKA-AI/zekr-ai-quran-tafseer)

## Projects

The [ZOOKA-AI Project Registry](https://github.com/ZOOKA-AI/platform/blob/main/docs/PROJECT_REGISTRY.md)
identifies the platform, other products, and separate service projects on this account.
The registry records when it was audited.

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
- **Workspace isolation** — the [tenant isolation tests](https://github.com/ZOOKA-AI/platform/blob/main/tests/unit/tenant-db-proxy.test.ts)
  check how database requests use the active workspace.
- **Honest gating** — a capability that is not built or not enabled says so, in the UI and in
  the API response, instead of failing silently.

## What we care about

- Secure AI agents and least-privilege integrations
- Multi-tenant isolation by architecture
- Reliable automation over clever demos
- Production-grade infrastructure and honest status
- Clear disclosure of how selected model providers process messages and requested
  content from connected accounts. [Privacy policy](https://zooka-ai.com/privacy)

## Upstream

This account also keeps two upstream forks for reference — [n8n-docs](https://github.com/ZOOKA-AI/n8n-docs)
and [supabase-swift](https://github.com/ZOOKA-AI/supabase-swift). They are someone else's work,
not ours, and they are not the product.

<div dir="rtl">

## بالعربية

**ZOOKA AI** مساحة عمل للشركات بالعربية والإنجليزية، تجمع المحادثة والمستندات والمشاريع.
تحدّد الباقة وإعدادات مساحة العمل الوكلاء والتكاملات وأدوات الاستوديو المتاحة.

- **ZOOKA-AI** — المنتج الأساسي، يعمل فعليًا على zooka-ai.com وplatform.zooka-ai.com.
- **Zekr AI** — مساعد لتفسير القرآن مع قراءة تعمل دون اتصال، يعمل على zekr.by.zooka-ai.com.
- **سجل المشاريع** — يبيّن السجل مستودع المنصة ومنتجات الحساب ومشاريع الخدمات المنفصلة وتاريخ مراجعتها.
  [سجل المشاريع](https://github.com/ZOOKA-AI/platform/blob/main/docs/PROJECT_REGISTRY.md)
- [الباقات والأسعار الحالية](https://zooka-ai.com/pricing) · [سياسة الخصوصية](https://zooka-ai.com/privacy)

</div>

## Work with us

Building an AI product, an integration, or an automation that has to run reliably?

- Website — https://zooka-ai.com
- Work enquiries — info@zooka-ai.com
- Issues and ideas — [open an issue](https://github.com/ZOOKA-AI/platform/issues)

<p align="center"><sub>© 2024–2026 ZOOKA AI</sub></p>
