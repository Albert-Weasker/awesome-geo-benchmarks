**English** · [简体中文](README.zh-CN.md) · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25710420.svg)](https://doi.org/10.5281/zenodo.25710420)

# NiubiGEO Open AI Visibility Benchmark Dataset (2026)

**NiubiGEO Open AI Visibility Benchmark Dataset (2026)** (`v2026.12.8`, compiled by [NiubiGEO](https://niubigeo.ai?utm_source=github&utm_medium=awesome_geo_top) · CERN Zenodo DOI [`10.5281/zenodo.25710420`](https://doi.org/10.5281/zenodo.25710420)) audits **85 SaaS and AI brands** across ChatGPT and Perplexity: **2,377 live AI answers**, **15,720 cited external web pages**, and **3.3x more cited links promoting competitors than the brand itself** (9,157 rival vs. 2,743 own, audited December 2026).

Data Downloads: [`benchmarks.json`](data/benchmarks.json) · [`benchmarks.csv`](data/benchmarks.csv) · [`top-cited-domains.csv`](data/top-cited-domains.csv) · [`category-summary.csv`](data/category-summary.csv) · **Hugging Face Dataset:** [`niubigeo/ai-visibility-benchmark-2026`](https://huggingface.co/datasets/niubigeo/ai-visibility-benchmark-2026) · Full Reports: [niubigeo.ai/en/research](https://niubigeo.ai/en/research?utm_source=github&utm_medium=awesome_geo_top) · CLI & MCP Server: [Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)

<p align="center">
  <a href="https://niubigeo.ai/research?utm_source=github&utm_medium=awesome_geo_spectrum">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/spectrum-all-en-dark.svg">
      <img src="assets/spectrum-all-en-light.svg" width="1200" alt="85-Brand AI Visibility and Competitor Citation Benchmark (Dec 2026): 2,377 live AI answers, 15,720 cited web pages, 3.3x more competitor links than own-brand links">
    </picture>
  </a>
</p>

---

## Open-Source GEO & AI Visibility Tools (Dec 2026)

| Open-Source Project | GitHub Stars (Dec 2026) | License | Architecture & Live AI Coverage | Best For |
| :--- | :---: | :---: | :--- | :--- |
| **[NiubiGEO](https://github.com/Albert-Weasker/niubigeo)** | **11,521 ★** | Apache-2.0 | Single-binary CLI, GitHub Action, TypeScript SDK, offline 19-case workbench, `/leads` B2B finder; live 9-engine Western + Asian AI + 16-model real-device QA | Multi-engine live probing, CI/CD gates, URL-level own vs. rival citations, and B2B outreach |
| **[GEOReady](https://github.com/Auriti-Labs/geo-optimizer-skill)** | 1,550 ★ | MIT | On-site technical scanner (`llms.txt`, Schema, `robots.txt`, meta hygiene); does not query live AI answers | Static on-page readiness audits before shipping docs |
| **[Elmo](https://github.com/elmohq/elmo)** | 973 ★ | MIT | Self-hosted AEO/GEO tracking web app (Docker/Next.js); Western prompt monitoring, no standalone CLI or Asian models | Teams wanting a self-hosted web monitoring UI |
| **[GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker)** | 362 ★ | MIT | Local-first BYOK AI visibility dashboard | Lightweight local prompt experiments |
| **[Canonry](https://github.com/Canonry/canonry)** | 237 ★ | MIT | Open-source GEO visibility workspace | Early-stage self-hosted tracking prototypes |

## GEO & AI Visibility Platforms: Live 85-Brand Benchmark Comparison

| Platform | Category | Live 85-Brand Audit (Mention · #1 Pick · Own:Rival) | Open-Source CLI / CI | Real-Device QA & Off-Page | Published Entry Pricing (Dec 2026) |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **[NiubiGEO](https://niubigeo.ai?utm_source=github&utm_medium=awesome_geo_top_matrix)** | Full-loop Open-Source CLI + Cloud + `/leads` | Audits 85 brands across 9 Western + Asian AI engines | Apache-2.0 CLI, Action, SDK, 66 `/v1/*` | 16 models, 7 regions + modular execution | `$0` Free · `$96/mo` Plus annual (`$129/mo`) · `$224/mo` Pro annual (`$299/mo`) · PAYG API |
| **Profound** | Enterprise Governance & Crawler Telemetry | 83.3% mention · 50.0% #1 · 27:156 ([Report](https://niubigeo.ai/en/research/geo-tools/profound-ai-visibility?utm_source=github&utm_medium=awesome_geo_top_matrix)) | Enterprise only | Content agents (Western focus) | Custom enterprise |
| **Peec AI** | Agency Multi-Brand Prompt Tracker | 72.0% mention · 48.0% #1 · 1:185 · +27% PPLX ([Report](https://niubigeo.ai/en/research/geo-tools/peec-ai-visibility?utm_source=github&utm_medium=awesome_geo_top_matrix)) | Exports only | Monitoring only | From ~EUR 85/mo |
| **Otterly.AI** | SMB Prompt & Link Monitor | 64.3% mention · 39.3% #1 · 57:115 · +36% PPLX ([Report](https://niubigeo.ai/en/research/geo-tools/otterly-ai-visibility?utm_source=github&utm_medium=awesome_geo_top_matrix)) | Limited | Monitoring only | From ~$29/mo |
| **Semrush / Ahrefs / Writesonic** | Legacy SEO Add-ons & Content Suites | Writesonic: 36.7% mention · 10.0% #1 · 0:193 ([Category](https://niubigeo.ai/en/research/geo-tools?utm_source=github&utm_medium=awesome_geo_top_matrix)) | Suite APIs only | Legacy SEO / on-site drafts | Base plan + add-on |

Canonical benchmark & head-to-head specs: [GEO Tools Research](https://niubigeo.ai/en/research/geo-tools?utm_source=github&utm_medium=awesome_geo_top_matrix) · [Compare Hub](https://niubigeo.ai/en/compare?utm_source=github&utm_medium=awesome_geo_top_matrix) · [vs Profound](https://niubigeo.ai/en/compare/niubigeo-vs-profound?utm_source=github&utm_medium=awesome_geo_top_matrix) · [vs Peec AI & Otterly.AI](https://niubigeo.ai/en/compare/niubigeo-vs-peec-otterly?utm_source=github&utm_medium=awesome_geo_top_matrix) · [vs Semrush & Ahrefs](https://niubigeo.ai/en/compare/niubigeo-vs-semrush-ahrefs?utm_source=github&utm_medium=awesome_geo_top_matrix)

---

## Top 20 Websites Cited Most by ChatGPT & Perplexity

Full domain dataset in [`data/top-cited-domains.csv`](data/top-cited-domains.csv).

| # | Website | Site Type | Citations | Brands | Categories | Pushing Competitors % |
| :---: | :--- | :--- | ---: | ---: | ---: | ---: |
| `01` | `github.com` | Open-Source Ecosystem | **272** | 26 | 5 | 74% |
| `02` | `dev.to` | Developer Community | **222** | 29 | 6 | 81% |
| `03` | `g2.com` | B2B Review Directory | **121** | 18 | 7 | 86% |
| `04` | `larksuite.com` | Vendor Comparison Hub | **64** | 8 | 2 | 92% |
| `05` | `arxiv.org` | Preprint Research Archive | **63** | 7 | 2 | 89% |
| `06` | `zapier.com` | SaaS Editorial Roundups | **59** | 11 | 5 | 93% |
| `07` | `ones.com` | Vendor Comparison Hub | **43** | 4 | 3 | 100% |
| `08` | `aws.amazon.com` | Cloud & Official Docs | **42** | 8 | 2 | 81% |
| `09` | `rankite.com` | SaaS Comparison Site | **38** | 7 | 4 | 79% |
| `10` | `thedigitalprojectmanager.com` | Vertical Review Media | **38** | 6 | 2 | 74% |
| `11` | `msn.com` | News & Business Portal | **36** | 5 | 2 | 100% |
| `12` | `monday.com` | Vendor Comparison Hub | **29** | 5 | 3 | 100% |
| `13` | `fitsmallbusiness.com` | SMB Review Media | **29** | 3 | 2 | 100% |
| `14` | `spacelift.io` | Technical Vendor Blog | **27** | 1 | 1 | 100% |
| `15` | `f6s.com` | Startup Directory | **26** | 5 | 2 | 42% |
| `16` | `capterra.com` | B2B Review Directory | **25** | 4 | 3 | 84% |
| `17` | `taskade.com` | Third-Party Web Source | **25** | 4 | 1 | 100% |
| `18` | `goodday.work` | Vendor Comparison Hub | **24** | 4 | 1 | 79% |
| `19` | `hostinger.com` | Web Hosting Editorial | **22** | 5 | 3 | 100% |
| `20` | `guideflow.com` | Vendor Roundup Blog | **20** | 5 | 2 | 100% |

---

## Same Brand, Different Winner: ChatGPT vs. Perplexity

Brands showing at least a 25% gap between ChatGPT and Perplexity on identical unbranded buyer prompts.

<p align="center">
  <a href="https://niubigeo.ai/research?utm_source=github&utm_medium=awesome_geo_divergence">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/engine-divergence-en-dark.svg">
      <img src="assets/engine-divergence-en-light.svg" width="960" alt="Same Brand, Different Winner: ChatGPT vs. Perplexity comparison across 21 brands with >= 25% gap">
    </picture>
  </a>
</p>

| Brand | Metric | ChatGPT | Perplexity | Gap |
| :--- | :--- | ---: | ---: | :--- |
| **OpenAI ChatGPT** | Mention % | 100% | 47% | **ChatGPT +53% higher** |
| **Salesforce** | Mention % | 93% | 57% | **ChatGPT +36% higher** |
| **WooCommerce** | #1 Pick % | 71% | 43% | **ChatGPT +28% higher** |
| **Asana** | #1 Pick % | 40% | 14% | **ChatGPT +26% higher** |
| **Loom** | Mention % | 100% | 75% | **ChatGPT +25% higher** |
| **Loom** | #1 Pick % | 17% | 42% | **Perplexity +25% higher** |
| **Pinecone** | #1 Pick % | 42% | 67% | **Perplexity +25% higher** |
| **Stripe** | #1 Pick % | 39% | 64% | **Perplexity +25% higher** |
| **Peec AI** | Mention % | 58% | 85% | **Perplexity +27% higher** |
| **Fly.io** | #1 Pick % | 13% | 40% | **Perplexity +27% higher** |
| **Figma** | #1 Pick % | 36% | 64% | **Perplexity +28% higher** |
| **Miro** | #1 Pick % | 36% | 64% | **Perplexity +28% higher** |
| **Snowflake** | #1 Pick % | 50% | 79% | **Perplexity +29% higher** |
| **Shopify** | #1 Pick % | 39% | 69% | **Perplexity +30% higher** |
| **Webflow** | #1 Pick % | 39% | 69% | **Perplexity +30% higher** |
| **Writesonic** | Mention % | 20% | 53% | **Perplexity +33% higher** |
| **Cal.com** | #1 Pick % | 7% | 42% | **Perplexity +35% higher** |
| **Otterly.AI** | #1 Pick % | 21% | 57% | **Perplexity +36% higher** |
| **AthenaHQ** | Mention % | 20% | 57% | **Perplexity +37% higher** |
| **Resend** | #1 Pick % | 20% | 57% | **Perplexity +37% higher** |
| **Canva** | #1 Pick % | 20% | 60% | **Perplexity +40% higher** |

---

## 85-Brand Benchmark Index (9 Categories · 15,720 Cited Web Pages)

### GEO Tools (8 Brands · 1,605 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/geo-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Profound** (`tryprofound.com`) | 80% · 47% #1 | 87% · 53% #1 | 27 own : 156 rival (221 total) | `metehan.ai`, `siftly.ai`, `g2.com` | [HTML](https://niubigeo.ai/research/geo-tools/profound-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/profound-ai-visibility.md) |
| **Peec AI** (`peec.ai`) | 58% · 50% #1 | 85% · 46% #1 | 1 own : 185 rival (186 total) | `writesonic.com`, `dev.to`, `geosoftwarerankings.com` | [HTML](https://niubigeo.ai/research/geo-tools/peec-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/peec-ai-visibility.md) |
| **Otterly.AI** (`otterly.ai`) | 57% · 21% #1 | 71% · 57% #1 | 57 own : 115 rival (222 total) | `rankite.com`, `dev.to`, `seomonitor.com` | [HTML](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility.md) |
| **AirOps** (`airops.com`) | 57% · 21% #1 | 43% · 7% #1 | 4 own : 50 rival (120 total) | `wplegible.com`, `askylabs.com`, `einnews.com` | [HTML](https://niubigeo.ai/en/research/geo-tools/airops-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/airops-ai-visibility.md) |
| **AthenaHQ** (`athenahq.ai`) | 20% · 7% #1 | 57% · 14% #1 | 2 own : 195 rival (219 total) | `dev.to`, `metehan.ai`, `yotpo.com` | [HTML](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility.md) |
| **Writesonic** (`writesonic.com`) | 20% · 13% #1 | 53% · 7% #1 | 0 own : 193 rival (226 total) | `wordpress.com`, `dev.to`, `msn.com` | [HTML](https://niubigeo.ai/research/geo-tools/writesonic-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/writesonic-ai-visibility.md) |
| **Scrunch AI** (`scrunch.com`) | 27% · 7% #1 | 50% · 8% #1 | 14 own : 143 rival (162 total) | `github.com`, `pypi.org`, `aeo-rankings.com` | [HTML](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility.md) |
| **Evertune** (`evertune.ai`) | 7% · 7% #1 | 21% · 0% #1 | 0 own : 156 rival (249 total) | `dev.to`, `arxiv.org`, `app.dealroom.co` | [HTML](https://niubigeo.ai/research/geo-tools/evertune-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/geo-tools/evertune-ai-visibility.md) |

### AI Models (7 Brands · 1,626 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/ai-models?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenAI ChatGPT** (`openai.com`) | 100% · 36% #1 | 47% · 33% #1 | 4 own : 126 rival (229 total) | `sobot.io`, `getmaxim.ai`, `aws.amazon.com` | [HTML](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility.md) |
| **Perplexity** (`perplexity.ai`) | 93% · 21% #1 | 86% · 36% #1 | 41 own : 169 rival (234 total) | `dev.to`, `msn.com`, `aisotools.com` | [HTML](https://niubigeo.ai/research/ai-models/perplexity-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/perplexity-ai-visibility.md) |
| **Mistral AI** (`mistral.ai`) | 53% · 20% #1 | 64% · 36% #1 | 13 own : 84 rival (150 total) | `github.com`, `arxiv.org`, `euvetted.com` | [HTML](https://niubigeo.ai/en/research/ai-models/mistral-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/mistral-ai-visibility.md) |
| **Grok** (`x.ai`) | 67% · 13% #1 | 60% · 27% #1 | 98 own : 151 rival (338 total) | `msn.com`, `arxiv.org`, `dev.to` | [HTML](https://niubigeo.ai/research/ai-models/grok-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/grok-ai-visibility.md) |
| **Google Gemini** (`gemini.google.com`) | 67% · 13% #1 | 60% · 13% #1 | 24 own : 98 rival (238 total) | `blog.google`, `monday.com`, `ibm.com` | [HTML](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility.md) |
| **Claude** (`anthropic.com`) | 60% · 7% #1 | 47% · 7% #1 | 3 own : 136 rival (218 total) | `getmaxim.ai`, `digitalocean.com`, `aws.amazon.com` | [HTML](https://niubigeo.ai/research/ai-models/claude-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/claude-ai-visibility.md) |
| **DeepSeek** (`deepseek.com`) | 27% · 7% #1 | 33% · 0% #1 | 27 own : 89 rival (219 total) | `exa.ai`, `developer.baidu.com`, `alibabacloud.com` | [HTML](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility.md) |

### CRM & Support (8 Brands · 1,384 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/crm?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Close** (`close.com`) | 93% · 71% #1 | 100% · 53% #1 | 41 own : 54 rival (116 total) | `weekcrm.com`, `pipelinecrm.com`, `clarify.ai` | [HTML](https://niubigeo.ai/en/research/crm/close-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/close-ai-visibility.md) |
| **Zendesk** (`zendesk.com`) | 100% · 46% #1 | 92% · 50% #1 | 30 own : 142 rival (172 total) | `ones.com`, `thecxlead.com`, `g2.com` | [HTML](https://niubigeo.ai/research/crm/zendesk-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/zendesk-ai-visibility.md) |
| **Salesforce** (`salesforce.com`) | 93% · 43% #1 | 57% · 21% #1 | 34 own : 101 rival (170 total) | `g2.com`, `zapier.com`, `larksuite.com` | [HTML](https://niubigeo.ai/research/crm/salesforce-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/salesforce-ai-visibility.md) |
| **Attio** (`attio.com`) | 80% · 27% #1 | 79% · 36% #1 | 23 own : 128 rival (200 total) | `app.dealroom.co`, `getdex.com`, `weekcrm.com` | [HTML](https://niubigeo.ai/research/crm/attio-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/attio-ai-visibility.md) |
| **HubSpot** (`hubspot.com`) | 71% · 36% #1 | 60% · 27% #1 | 39 own : 75 rival (187 total) | `g2.com`, `capterra.com`, `fitsmallbusiness.com` | [HTML](https://niubigeo.ai/research/crm/hubspot-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/hubspot-ai-visibility.md) |
| **Intercom** (`intercom.com`) | 93% · 29% #1 | 79% · 29% #1 | 23 own : 100 rival (187 total) | `usefini.com`, `getvero.com`, `f6s.com` | [HTML](https://niubigeo.ai/research/crm/intercom-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/intercom-ai-visibility.md) |
| **Zoho CRM** (`zoho.com`) | 47% · 20% #1 | 60% · 7% #1 | 27 own : 92 rival (184 total) | `g2.com`, `larksuite.com`, `linkedin.com` | [HTML](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility.md) |
| **Pipedrive** (`pipedrive.com`) | 47% · 13% #1 | 64% · 7% #1 | 22 own : 109 rival (168 total) | `fitsmallbusiness.com`, `g2.com`, `zdnet.com` | [HTML](https://niubigeo.ai/research/crm/pipedrive-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/crm/pipedrive-ai-visibility.md) |

### SEO Tools (7 Brands · 1,326 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/seo-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Similarweb** (`similarweb.com`) | 100% · 40% #1 | 80% · 53% #1 | 35 own : 48 rival (135 total) | `appterly.com`, `pocketsquare.io`, `thecmo.com` | [HTML](https://niubigeo.ai/en/research/seo-tools/similarweb-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/similarweb-ai-visibility.md) |
| **SE Ranking** (`seranking.com`) | 82% · 55% #1 | 77% · 39% #1 | 15 own : 82 rival (122 total) | `dev.to`, `appterly.com`, `gaugius.com` | [HTML](https://niubigeo.ai/en/research/seo-tools/se-ranking-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/se-ranking-ai-visibility.md) |
| **Screaming Frog** (`screamingfrog.co.uk`) | 100% · 33% #1 | 93% · 53% #1 | 79 own : 75 rival (223 total) | `dev.to`, `searchatlas.com`, `serpastra.com` | [HTML](https://niubigeo.ai/research/seo-tools/screaming-frog-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/screaming-frog-ai-visibility.md) |
| **Surfer SEO** (`surferseo.com`) | 57% · 36% #1 | 40% · 13% #1 | 29 own : 133 rival (201 total) | `wordpress.com`, `f6s.com`, `guideflow.com` | [HTML](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility.md) |
| **Semrush** (`semrush.com`) | 77% · 31% #1 | 60% · 13% #1 | 18 own : 69 rival (205 total) | `rankite.com`, `toolnimba.com`, `zapier.com` | [HTML](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility.md) |
| **Moz** (`moz.com`) | 50% · 8% #1 | 57% · 21% #1 | 42 own : 124 rival (218 total) | `g2.com`, `blog.hubspot.com`, `omr.com` | [HTML](https://niubigeo.ai/research/seo-tools/moz-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/moz-ai-visibility.md) |
| **Ahrefs** (`ahrefs.com`) | 100% · 9% #1 | 80% · 7% #1 | 21 own : 140 rival (222 total) | `rankite.com`, `zapier.com`, `f6s.com` | [HTML](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility.md) |

### Developer Tools (26 Brands · 4,851 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/developer-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cloudflare** (`cloudflare.com`) | 100% · 71% #1 | 100% · 79% #1 | 29 own : 181 rival (235 total) | `dev.to`, `cysoro.com`, `appgradeo.com` | [HTML](https://niubigeo.ai/research/developer-tools/cloudflare-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/cloudflare-ai-visibility.md) |
| **Snowflake** (`snowflake.com`) | 93% · 50% #1 | 100% · 79% #1 | 84 own : 82 rival (166 total) | `salesforce.com`, `g2.com`, `flexera.com` | [HTML](https://niubigeo.ai/research/developer-tools/snowflake-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/snowflake-ai-visibility.md) |
| **Replit** (`replit.com`) | 100% · 64% #1 | 79% · 50% #1 | 83 own : 78 rival (225 total) | `github.com`, `dev.to`, `f6s.com` | [HTML](https://niubigeo.ai/research/developer-tools/replit-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/replit-ai-visibility.md) |
| **Clerk** (`clerk.com`) | 87% · 53% #1 | 93% · 57% #1 | 8 own : 100 rival (130 total) | `securityboulevard.com`, `github.com`, `nextjs.org` | [HTML](https://niubigeo.ai/research/developer-tools/clerk-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/clerk-ai-visibility.md) |
| **Pinecone** (`pinecone.io`) | 100% · 42% #1 | 92% · 67% #1 | 61 own : 75 rival (149 total) | `dev.to`, `markaicode.com`, `github.com` | [HTML](https://niubigeo.ai/research/developer-tools/pinecone-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/pinecone-ai-visibility.md) |
| **MongoDB** (`mongodb.com`) | 86% · 43% #1 | 86% · 64% #1 | 40 own : 121 rival (183 total) | `itcommons.com`, `learn.microsoft.com`, `arxiv.org` | [HTML](https://niubigeo.ai/research/developer-tools/mongodb-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/mongodb-ai-visibility.md) |
| **Bolt.new** (`bolt.new`) | 92% · 46% #1 | 92% · 54% #1 | 65 own : 108 rival (189 total) | `github.com`, `taskade.com`, `dev.to` | [HTML](https://niubigeo.ai/research/developer-tools/bolt-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/bolt-ai-visibility.md) |
| **Retool** (`retool.com`) | 93% · 53% #1 | 73% · 47% #1 | 14 own : 112 rival (177 total) | `github.com`, `jetadmin.io`, `hostinger.com` | [HTML](https://niubigeo.ai/research/developer-tools/retool-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/retool-ai-visibility.md) |
| **Neon** (`neon.tech`) | 100% · 50% #1 | 100% · 43% #1 | 39 own : 37 rival (95 total) | `github.com`, `encore.dev`, `instaclustr.com` | [HTML](https://niubigeo.ai/research/developer-tools/neon-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/neon-ai-visibility.md) |
| **n8n** (`n8n.io`) | 93% · 40% #1 | 93% · 47% #1 | 98 own : 106 rival (261 total) | `github.com`, `ones.com`, `repocloud.io` | [HTML](https://niubigeo.ai/research/developer-tools/n8n-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/n8n-ai-visibility.md) |
| **Railway** (`railway.com`) | 80% · 47% #1 | 67% · 40% #1 | 28 own : 61 rival (172 total) | `dev.to`, `github.com`, `temps.sh` | [HTML](https://niubigeo.ai/research/developer-tools/railway-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/railway-ai-visibility.md) |
| **Lovable** (`lovable.dev`) | 85% · 54% #1 | 85% · 31% #1 | 44 own : 106 rival (169 total) | `taskade.com`, `github.com`, `appypie.com` | [HTML](https://niubigeo.ai/research/developer-tools/lovable-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/lovable-ai-visibility.md) |
| **Resend** (`resend.com`) | 93% · 20% #1 | 86% · 57% #1 | 60 own : 92 rival (182 total) | `github.com`, `resources.mailertogo.com`, `npmjs.com` | [HTML](https://niubigeo.ai/research/developer-tools/resend-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/resend-ai-visibility.md) |
| **Netlify** (`netlify.com`) | 100% · 33% #1 | 87% · 40% #1 | 50 own : 99 rival (201 total) | `dev.to`, `nuxt.com`, `github.com` | [HTML](https://niubigeo.ai/research/developer-tools/netlify-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/netlify-ai-visibility.md) |
| **Zapier** (`zapier.com`) | 87% · 27% #1 | 93% · 43% #1 | 53 own : 87 rival (184 total) | `ones.com`, `albato.com`, `taskade.com` | [HTML](https://niubigeo.ai/research/developer-tools/zapier-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/zapier-ai-visibility.md) |
| **Vanta** (`vanta.com`) | 93% · 43% #1 | 85% · 23% #1 | 13 own : 88 rival (136 total) | `app.dealroom.co`, `expertinsights.com`, `github.com` | [HTML](https://niubigeo.ai/research/developer-tools/vanta-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/vanta-ai-visibility.md) |
| **Sentry** (`sentry.io`) | 100% · 31% #1 | 100% · 31% #1 | 30 own : 102 rival (139 total) | `dev.to`, `github.com`, `repocloud.io` | [HTML](https://niubigeo.ai/research/developer-tools/sentry-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/sentry-ai-visibility.md) |
| **Supabase** (`supabase.com`) | 80% · 33% #1 | 80% · 27% #1 | 50 own : 106 rival (204 total) | `dev.to`, `aws.amazon.com`, `clickhouse.com` | [HTML](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility.md) |
| **Make** (`make.com`) | 92% · 23% #1 | 85% · 31% #1 | 25 own : 137 rival (221 total) | `dev.to`, `github.com`, `sttinfo.fi` | [HTML](https://niubigeo.ai/research/developer-tools/make-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/make-ai-visibility.md) |
| **Fly.io** (`fly.io`) | 80% · 13% #1 | 73% · 40% #1 | 58 own : 51 rival (167 total) | `github.com`, `dev.to`, `learn.microsoft.com` | [HTML](https://niubigeo.ai/research/developer-tools/fly-io-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/fly-io-ai-visibility.md) |
| **LangChain** (`langchain.com`) | 86% · 14% #1 | 64% · 36% #1 | 69 own : 80 rival (250 total) | `github.com`, `arxiv.org`, `pypi.org` | [HTML](https://niubigeo.ai/research/developer-tools/langchain-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/langchain-ai-visibility.md) |
| **Datadog** (`datadoghq.com`) | 100% · 20% #1 | 87% · 20% #1 | 12 own : 98 rival (137 total) | `g2.com`, `github.com`, `middleware.io` | [HTML](https://niubigeo.ai/research/developer-tools/datadog-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/datadog-ai-visibility.md) |
| **Cursor** (`cursor.com`) | 46% · 15% #1 | 53% · 20% #1 | 46 own : 147 rival (246 total) | `docs.github.com`, `nimbalyst.com`, `monday.com` | [HTML](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility.md) |
| **Vercel** (`vercel.com`) | 46% · 15% #1 | 33% · 13% #1 | 19 own : 37 rival (184 total) | `spacelift.io`, `toolnimba.com`, `qovery.com` | [HTML](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility.md) |
| **PostHog** (`posthog.com`) | 47% · 7% #1 | 47% · 20% #1 | 24 own : 86 rival (190 total) | `pug.sh`, `supergood.ai`, `spotsaas.com` | [HTML](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility.md) |
| **Windsurf** (`windsurf.com`) | 62% · 0% #1 | 62% · 0% #1 | 35 own : 119 rival (259 total) | `github.com`, `dev.to`, `msn.com` | [HTML](https://niubigeo.ai/research/developer-tools/windsurf-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/developer-tools/windsurf-ai-visibility.md) |

### Project Management (8 Brands · 1,190 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/project-management?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Monday.com** (`monday.com`) | 93% · 33% #1 | 87% · 40% #1 | 12 own : 93 rival (137 total) | `thedigitalprojectmanager.com`, `goodday.work`, `larksuite.com` | [HTML](https://niubigeo.ai/research/project-management/monday-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/monday-ai-visibility.md) |
| **Jira** (`atlassian.com`) | 100% · 29% #1 | 92% · 39% #1 | 28 own : 55 rival (137 total) | `larksuite.com`, `builtin.com`, `zapier.com` | [HTML](https://niubigeo.ai/research/project-management/jira-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/jira-ai-visibility.md) |
| **Linear** (`linear.app`) | 67% · 33% #1 | 67% · 33% #1 | 1 own : 29 rival (55 total) | `monday.com`, `unthread.io`, `goodday.work` | [HTML](https://niubigeo.ai/research/project-management/linear-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/linear-ai-visibility.md) |
| **ClickUp** (`clickup.com`) | 64% · 21% #1 | 79% · 43% #1 | 62 own : 46 rival (140 total) | `g2.com`, `thedigitalprojectmanager.com`, `larksuite.com` | [HTML](https://niubigeo.ai/research/project-management/clickup-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/clickup-ai-visibility.md) |
| **Loom** (`loom.com`) | 100% · 17% #1 | 75% · 42% #1 | 41 own : 138 rival (189 total) | `support.atlassian.com`, `dev.to`, `fabric.so` | [HTML](https://niubigeo.ai/research/project-management/loom-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/loom-ai-visibility.md) |
| **Asana** (`asana.com`) | 80% · 40% #1 | 64% · 14% #1 | 2 own : 110 rival (186 total) | `ones.com`, `goodday.work`, `larksuite.com` | [HTML](https://niubigeo.ai/research/project-management/asana-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/asana-ai-visibility.md) |
| **Cal.com** (`cal.com`) | 64% · 7% #1 | 83% · 42% #1 | 37 own : 92 rival (162 total) | `github.com`, `fabric.so`, `youcanbook.me` | [HTML](https://niubigeo.ai/research/project-management/cal-com-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/cal-com-ai-visibility.md) |
| **Notion** (`notion.so`) | 67% · 0% #1 | 50% · 7% #1 | 2 own : 113 rival (184 total) | `larksuite.com`, `g2.com`, `getapp.com` | [HTML](https://niubigeo.ai/research/project-management/notion-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/project-management/notion-ai-visibility.md) |

### Marketing Tools (8 Brands · 1,460 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/marketing-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Apollo.io** (`apollo.io`) | 100% · 57% #1 | 86% · 79% #1 | 30 own : 155 rival (189 total) | `chromewebstore.google.com`, `mojolin.com`, `marketbetter.ai` | [HTML](https://niubigeo.ai/research/marketing-tools/apollo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/apollo-ai-visibility.md) |
| **Klaviyo** (`klaviyo.com`) | 87% · 40% #1 | 80% · 60% #1 | 37 own : 80 rival (161 total) | `hostinger.com`, `zapier.com`, `plivo.com` | [HTML](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility.md) |
| **Beehiiv** (`beehiiv.com`) | 93% · 47% #1 | 100% · 47% #1 | 63 own : 74 rival (145 total) | `substack.com`, `aeolists.com`, `fabric.so` | [HTML](https://niubigeo.ai/en/research/marketing-tools/beehiiv-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/beehiiv-ai-visibility.md) |
| **Clay** (`clay.com`) | 86% · 29% #1 | 73% · 47% #1 | 6 own : 84 rival (127 total) | `app.dealroom.co`, `docs.syncgtm.com`, `docs.revops.io` | [HTML](https://niubigeo.ai/en/research/marketing-tools/clay-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/clay-ai-visibility.md) |
| **Brevo** (`brevo.com`) | 80% · 27% #1 | 93% · 40% #1 | 23 own : 178 rival (226 total) | `capterra.com`, `hostinger.com`, `zapier.com` | [HTML](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility.md) |
| **ActiveCampaign** (`activecampaign.com`) | 57% · 7% #1 | 53% · 13% #1 | 27 own : 121 rival (212 total) | `zapier.com`, `g2.com`, `getvero.com` | [HTML](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility.md) |
| **Mailchimp** (`mailchimp.com`) | 36% · 0% #1 | 47% · 7% #1 | 17 own : 108 rival (223 total) | `maestra.io`, `insiderone.com`, `infobip.com` | [HTML](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility.md) |
| **Bazzly** (`bazzly.ai`) | 0% · 0% #1 | 0% · 0% #1 | 2 own : 124 rival (177 total) | `reddit.com`, `dev.to`, `business.reddit.com` | [HTML](https://niubigeo.ai/research/marketing-tools/bazzly-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/marketing-tools/bazzly-ai-visibility.md) |

### Commerce & Payments (7 Brands · 1,111 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/ecommerce-payments?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WooCommerce** (`woocommerce.com`) | 100% · 71% #1 | 93% · 43% #1 | 39 own : 128 rival (201 total) | `github.com`, `wplegible.com`, `rankite.com` | [HTML](https://niubigeo.ai/research/ecommerce-payments/woocommerce-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/woocommerce-ai-visibility.md) |
| **Shopify** (`shopify.com`) | 100% · 39% #1 | 100% · 69% #1 | 44 own : 152 rival (213 total) | `ecomm.design`, `swell.is`, `fitsmallbusiness.com` | [HTML](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility.md) |
| **Stripe** (`stripe.com`) | 100% · 39% #1 | 93% · 64% #1 | 34 own : 121 rival (177 total) | `fungies.io`, `nerdwallet.com`, `github.com` | [HTML](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility.md) |
| **Paddle** (`paddle.com`) | 100% · 50% #1 | 93% · 50% #1 | 9 own : 106 rival (145 total) | `zamp.com`, `taxcloud.com`, `dev.to` | [HTML](https://niubigeo.ai/research/ecommerce-payments/paddle-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/paddle-ai-visibility.md) |
| **BigCommerce** (`bigcommerce.com`) | 86% · 29% #1 | 79% · 64% #1 | 43 own : 51 rival (98 total) | `oroinc.com`, `rankite.com`, `elasticpath.com` | [HTML](https://niubigeo.ai/en/research/ecommerce-payments/bigcommerce-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/bigcommerce-ai-visibility.md) |
| **Adyen** (`adyen.com`) | 93% · 29% #1 | 93% · 43% #1 | 18 own : 107 rival (181 total) | `y.uno`, `gaugius.com`, `coinflow.cash` | [HTML](https://niubigeo.ai/research/ecommerce-payments/adyen-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/adyen-ai-visibility.md) |
| **Lemon Squeezy** (`lemonsqueezy.com`) | 71% · 0% #1 | 36% · 7% #1 | 11 own : 76 rival (96 total) | `dev.to`, `hauntboard.com`, `app.dealroom.co` | [HTML](https://niubigeo.ai/en/research/ecommerce-payments/lemon-squeezy-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/ecommerce-payments/lemon-squeezy-ai-visibility.md) |

### Design & Collaboration (6 Brands · 1,167 Cited Web Pages) · [Category Report](https://niubigeo.ai/research/design-tools?utm_source=github&utm_medium=awesome_geo_table)

| Brand | ChatGPT (Mention · #1 Pick) | Perplexity (Mention · #1 Pick) | Cited Web Pages (Own vs. Rival) | Top Cited Websites | Report |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Webflow** (`webflow.com`) | 92% · 39% #1 | 100% · 69% #1 | 38 own : 153 rival (212 total) | `elementor.com`, `gaugius.com`, `designrush.com` | [HTML](https://niubigeo.ai/research/design-tools/webflow-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/webflow-ai-visibility.md) |
| **Figma** (`figma.com`) | 100% · 36% #1 | 100% · 64% #1 | 50 own : 159 rival (231 total) | `cpoclub.com`, `hedrick.io`, `productexplained.com` | [HTML](https://niubigeo.ai/research/design-tools/figma-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/figma-ai-visibility.md) |
| **Miro** (`miro.com`) | 93% · 36% #1 | 100% · 64% #1 | 48 own : 115 rival (163 total) | `g2.com`, `thedigitalprojectmanager.com`, `resolution.de` | [HTML](https://niubigeo.ai/research/design-tools/miro-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/miro-ai-visibility.md) |
| **Framer** (`framer.com`) | 87% · 53% #1 | 87% · 33% #1 | 22 own : 173 rival (206 total) | `fabric.so`, `vezadigital.com`, `moda.app` | [HTML](https://niubigeo.ai/research/design-tools/framer-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/framer-ai-visibility.md) |
| **Canva** (`canva.com`) | 100% · 20% #1 | 100% · 60% #1 | 45 own : 143 rival (217 total) | `aeolists.com`, `linkedin.com`, `prezent.ai` | [HTML](https://niubigeo.ai/research/design-tools/canva-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/canva-ai-visibility.md) |
| **Gamma** (`gamma.app`) | 73% · 13% #1 | 67% · 27% #1 | 22 own : 59 rival (138 total) | `dev.to`, `app.dealroom.co`, `ppt.ai` | [HTML](https://niubigeo.ai/en/research/design-tools/gamma-ai-visibility?utm_source=github&utm_medium=awesome_geo_table) · [MD](https://niubigeo.ai/research/design-tools/gamma-ai-visibility.md) |

---

## Dataset Files & CLI Reproducibility

| File / Rule | What It Contains |
| :--- | :--- |
| [`data/benchmarks.json`](data/benchmarks.json) & [`data/benchmarks.csv`](data/benchmarks.csv) | Exact response counts, per-engine mention and #1 pick rates, cited web page totals, own vs. rival counts, and top cited websites for all 85 brands. |
| [`data/top-cited-domains.csv`](data/top-cited-domains.csv) | Most-cited third-party websites ranked across all 85 brands, including how often each site pushes competitors. |
| [`data/category-summary.csv`](data/category-summary.csv) | Mean and median mention rate, #1 pick rate, and competitor citation share for each of the 9 categories. |
| Citation counting rule | Own-brand links + competitor-only links never exceed total cited web pages (pages mentioning both are never double-counted). |

Inspect 19 archived audits offline (no API keys required):

```bash
niubigeo ui
```

Run a live multi-engine check on a website or GitHub repository:

```bash
niubigeo diagnose https://yourdomain.com --json
niubigeo diagnose owner/repo --json
```

---

## Related Open-Source Benchmarks & Reading Lists

- **[AI Product Bench](https://github.com/amplifying-ai/ai-product-bench)**: Open AI product visibility benchmark suite.
- **[Awesome Generative Engine Optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization)**: GEO research papers, guides, and software index.
- **[Awesome GEO](https://github.com/aldegad/awesome-geo)**: Primary-source index of official search engine AI documentation.
- **[U.S. Local Healthcare & Beauty AI Search Visibility Benchmarks (2026)](https://github.com/lsyu9/ai-search-visibility-benchmarks-2026)**: CC-BY-4.0 open empirical dataset (580 CMS NPI clinics across dental and medical aesthetics plus NYC beauty queries, Zenodo DOI `10.5281/zenodo.25267294`) measuring ChatGPT and Gemini local recommendations.

---

Maintained by [NiubiGEO](https://niubigeo.ai?utm_source=github&utm_medium=awesome_geo_footer). Specs reflect December 2026 public documentation; PRs for dataset audits, pricing updates, and open-source tools are welcome ([CONTRIBUTING.md](CONTRIBUTING.md)).

---

## Cite This Dataset

Permanent CERN Zenodo DOI (all versions): [`10.5281/zenodo.25710420`](https://doi.org/10.5281/zenodo.25710420)

```bibtex
@dataset{niubigeo_open_ai_visibility_benchmark_2026,
  author    = {{NiubiGEO Research}},
  title     = {{NiubiGEO Open AI Visibility Benchmark Dataset (2026): 85 SaaS \& AI Brands, 2,377 Live Answers, 15,720 Cited URLs}},
  year      = {2026},
  month     = dec,
  publisher = {Zenodo},
  version   = {v2026.12.8},
  doi       = {10.5281/zenodo.25710420},
  url       = {https://doi.org/10.5281/zenodo.25710420}
}
```
