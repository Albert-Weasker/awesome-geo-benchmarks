# Awesome GEO & AI Visibility Benchmarks

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Brands](https://img.shields.io/badge/Brands-34-10b981.svg)](https://niubigeo.ai/research)
[![Cited URLs](https://img.shields.io/badge/Cited_URLs-6,694-6366f1.svg)](https://niubigeo.ai/research)

**34 brands · 9 categories · 6,694 cited external URLs** (ChatGPT & Perplexity, 15 unbranded buyer prompts per brand, December 2026).

**[niubigeo.ai/research](https://niubigeo.ai/research)** · **[GEO Tools Category](https://niubigeo.ai/research/geo-tools)** · **[Compare Platforms](https://niubigeo.ai/compare)** · **[NiubiGEO CLI (`11k+` stars)](https://github.com/Albert-Weasker/niubigeo)** · **[JSON](data/benchmarks.json)** · **[CSV](data/benchmarks.csv)**

*Disclosure: Maintained by the NiubiGEO engineering team from live multi-engine runs and publicly listed December 2026 vendor pricing.*

---

## Dataset Schema (`data/benchmarks.json`, `data/benchmarks.csv`)

| Field | Type | Definition |
| :--- | :--- | :--- |
| `slug` | string | Canonical report identifier under `niubigeo.ai/research/{category_slug}/{slug}` |
| `category_slug` | string | Taxonomy key (`geo-tools`, `ai-models`, `crm`, `seo-tools`, `developer-tools`, `project-management`, `marketing-tools`, `ecommerce-payments`, `design-tools`) |
| `brand_name` / `brand_domain` | string | Audited brand name and primary domain |
| `tested_at` | string | Audit run date (`YYYY-MM-DD`) |
| `chatgpt_mention_rate` / `chatgpt_top_pick_rate` | string | Judged ChatGPT mention and `#1` pick count/rate across 15 unbranded buyer prompts |
| `perplexity_mention_rate` / `perplexity_top_pick_rate` | string | Judged Perplexity mention and `#1` pick count/rate across 15 unbranded buyer prompts |
| `total_cited_urls` | integer | Distinct external URLs retrieved across evaluated answers |
| `brand_supporting_urls` | integer | Cited URLs mentioning or supporting the audited brand |
| `competitor_supporting_urls` | integer | Cited URLs promoting competing products exclusively (`brand_supporting_urls + competitor_supporting_urls <= total_cited_urls`) |
| `top_peers` | string[] | Most frequently recommended competing products |
| `report_url` / `markdown_url` | string | Canonical HTML report URL and plain-text Markdown mirror (`.md`) |

---

## 34-Brand Benchmark Index (6,694 Cited URLs)

### GEO Tools · 5 Brands · 1,010 Cited URLs

[niubigeo.ai/research/geo-tools](https://niubigeo.ai/research/geo-tools)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Profound** | `tryprofound.com` | 12/15 (80.0%) / 7/15 (46.7%) | 13/15 (86.7%) / 8/15 (53.3%) | 221 | 27 : 156 | Semrush, Conductor, Peec AI | [HTML](https://niubigeo.ai/research/geo-tools/profound-ai-visibility) · [MD](https://niubigeo.ai/research/geo-tools/profound-ai-visibility.md) |
| **Peec AI** | `peec.ai` | 7/12 (58.3%) / 6/12 (50.0%) | 11/13 (84.6%) / 6/13 (46.2%) | 186 | 1 : 185 | Otterly.AI, Semrush, Scrunch AI | [HTML](https://niubigeo.ai/research/geo-tools/peec-ai-visibility) · [MD](https://niubigeo.ai/research/geo-tools/peec-ai-visibility.md) |
| **Otterly.AI** | `otterly.ai` | 8/14 (57.1%) / 3/14 (21.4%) | 10/14 (71.4%) / 8/14 (57.1%) | 222 | 57 : 115 | Peec AI, Semrush, Ahrefs | [HTML](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility) · [MD](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility.md) |
| **Scrunch AI** | `scrunch.com` | 4/15 (26.7%) / 1/15 (6.7%) | 6/12 (50.0%) / 1/12 (8.3%) | 162 | 14 : 143 | Profound, Peec AI, Semrush | [HTML](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility) · [MD](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility.md) |
| **AthenaHQ** | `athenahq.ai` | 3/15 (20.0%) / 1/15 (6.7%) | 8/14 (57.1%) / 2/14 (14.3%) | 219 | 2 : 195 | Profound, AirOps, Scrunch AI | [HTML](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility) · [MD](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility.md) |

### AI Models · 4 Brands · 904 Cited URLs

[niubigeo.ai/research/ai-models](https://niubigeo.ai/research/ai-models)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **OpenAI ChatGPT** | `openai.com` | 14/14 (100.0%) / 5/14 (35.7%) | 7/15 (46.7%) / 5/15 (33.3%) | 229 | 4 : 126 | Anthropic Claude API, Google Gemini, Amazon Bedrock | [HTML](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility) · [MD](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility.md) |
| **Claude** | `anthropic.com` | 9/15 (60.0%) / 1/15 (6.7%) | 7/15 (46.7%) / 1/15 (6.7%) | 218 | 3 : 136 | Amazon Bedrock, Azure OpenAI, Gemini Code Assist | [HTML](https://niubigeo.ai/research/ai-models/claude-ai-visibility) · [MD](https://niubigeo.ai/research/ai-models/claude-ai-visibility.md) |
| **Google Gemini** | `gemini.google.com` | 10/15 (66.7%) / 2/15 (13.3%) | 9/15 (60.0%) / 2/15 (13.3%) | 238 | 24 : 98 | Microsoft Copilot, OpenAI / ChatGPT, Anthropic Claude | [HTML](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility) · [MD](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility.md) |
| **DeepSeek** | `deepseek.com` | 4/15 (26.7%) / 1/15 (6.7%) | 5/15 (33.3%) / 0/15 (0.0%) | 219 | 27 : 89 | ChatGPT, Claude, Gemini | [HTML](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility) · [MD](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility.md) |

### CRM & Support · 5 Brands · 896 Cited URLs

[niubigeo.ai/research/crm](https://niubigeo.ai/research/crm)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **HubSpot** | `hubspot.com` | 10/14 (71.4%) / 5/14 (35.7%) | 9/15 (60.0%) / 4/15 (26.7%) | 187 | 39 : 75 | Zoho CRM, Salesforce, Pipedrive | [HTML](https://niubigeo.ai/research/crm/hubspot-ai-visibility) · [MD](https://niubigeo.ai/research/crm/hubspot-ai-visibility.md) |
| **Salesforce** | `salesforce.com` | 13/14 (92.9%) / 6/14 (42.9%) | 8/14 (57.1%) / 3/14 (21.4%) | 170 | 34 : 101 | Microsoft Dynamics 365, HubSpot, Zoho | [HTML](https://niubigeo.ai/research/crm/salesforce-ai-visibility) · [MD](https://niubigeo.ai/research/crm/salesforce-ai-visibility.md) |
| **Pipedrive** | `pipedrive.com` | 7/15 (46.7%) / 2/15 (13.3%) | 9/14 (64.3%) / 1/14 (7.1%) | 168 | 22 : 109 | HubSpot, Zoho CRM, Freshsales | [HTML](https://niubigeo.ai/research/crm/pipedrive-ai-visibility) · [MD](https://niubigeo.ai/research/crm/pipedrive-ai-visibility.md) |
| **Zoho CRM** | `zoho.com` | 7/15 (46.7%) / 3/15 (20.0%) | 9/15 (60.0%) / 1/15 (6.7%) | 184 | 27 : 92 | Salesforce Sales Cloud, Microsoft Dynamics 365, HubSpot Sales Hub | [HTML](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility) · [MD](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility.md) |
| **Intercom** | `intercom.com` | 13/14 (92.9%) / 4/14 (28.6%) | 11/14 (78.6%) / 4/14 (28.6%) | 187 | 23 : 100 | Zendesk, Freshdesk, Gladly | [HTML](https://niubigeo.ai/research/crm/intercom-ai-visibility) · [MD](https://niubigeo.ai/research/crm/intercom-ai-visibility.md) |

### SEO Tools · 4 Brands · 846 Cited URLs

[niubigeo.ai/research/seo-tools](https://niubigeo.ai/research/seo-tools)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Ahrefs** | `ahrefs.com` | 11/11 (100.0%) / 1/11 (9.1%) | 12/15 (80.0%) / 1/15 (6.7%) | 222 | 21 : 140 | Semrush, Surfer SEO, BrightLocal | [HTML](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility) · [MD](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility.md) |
| **Semrush** | `semrush.com` | 10/13 (76.9%) / 4/13 (30.8%) | 9/15 (60.0%) / 2/15 (13.3%) | 205 | 18 : 69 | Ahrefs, SE Ranking, Screaming Frog | [HTML](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility) · [MD](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility.md) |
| **Moz** | `moz.com` | 6/12 (50.0%) / 1/12 (8.3%) | 8/14 (57.1%) / 3/14 (21.4%) | 218 | 42 : 124 | Ahrefs, Semrush, SE Ranking | [HTML](https://niubigeo.ai/research/seo-tools/moz-ai-visibility) · [MD](https://niubigeo.ai/research/seo-tools/moz-ai-visibility.md) |
| **Surfer SEO** | `surferseo.com` | 8/14 (57.1%) / 5/14 (35.7%) | 6/15 (40.0%) / 2/15 (13.3%) | 201 | 29 : 133 | Frase, Clearscope, Semrush ContentShake AI | [HTML](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility) · [MD](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility.md) |

### Developer Tools · 4 Brands · 824 Cited URLs

[niubigeo.ai/research/developer-tools](https://niubigeo.ai/research/developer-tools)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Supabase** | `supabase.com` | 12/15 (80.0%) / 5/15 (33.3%) | 12/15 (80.0%) / 4/15 (26.7%) | 204 | 50 : 106 | Nhost, Appwrite, Aurora + Lambda | [HTML](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility) · [MD](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility.md) |
| **PostHog** | `posthog.com` | 7/15 (46.7%) / 1/15 (6.7%) | 7/15 (46.7%) / 3/15 (20.0%) | 190 | 24 : 86 | Amplitude, Mixpanel, Heap | [HTML](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility) · [MD](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility.md) |
| **Vercel** | `vercel.com` | 6/13 (46.2%) / 2/13 (15.4%) | 5/15 (33.3%) / 2/15 (13.3%) | 184 | 19 : 37 | Render, Fly.io, Netlify | [HTML](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility) · [MD](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility.md) |
| **Cursor** | `cursor.com` | 6/13 (46.2%) / 2/13 (15.4%) | 8/15 (53.3%) / 3/15 (20.0%) | 246 | 46 : 147 | Replit, Claude Code, Devin | [HTML](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility) · [MD](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility.md) |

### Project Management · 4 Brands · 565 Cited URLs

[niubigeo.ai/research/project-management](https://niubigeo.ai/research/project-management)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Linear** | `linear.app` | 2/3 (66.7%) / 1/3 (33.3%) | 2/3 (66.7%) / 1/3 (33.3%) | 55 | 1 : 29 | Atlassian Jira, ClickUp, GitLab | [HTML](https://niubigeo.ai/research/project-management/linear-ai-visibility) · [MD](https://niubigeo.ai/research/project-management/linear-ai-visibility.md) |
| **Notion** | `notion.so` | 8/12 (66.7%) / 0/12 (0.0%) | 7/14 (50.0%) / 1/14 (7.1%) | 184 | 2 : 113 | ClickUp, Google Workspace, Asana | [HTML](https://niubigeo.ai/research/project-management/notion-ai-visibility) · [MD](https://niubigeo.ai/research/project-management/notion-ai-visibility.md) |
| **ClickUp** | `clickup.com` | 9/14 (64.3%) / 3/14 (21.4%) | 11/14 (78.6%) / 6/14 (42.9%) | 140 | 62 : 46 | Jira, Google Workspace, Basecamp | [HTML](https://niubigeo.ai/research/project-management/clickup-ai-visibility) · [MD](https://niubigeo.ai/research/project-management/clickup-ai-visibility.md) |
| **Asana** | `asana.com` | 12/15 (80.0%) / 6/15 (40.0%) | 9/14 (64.3%) / 2/14 (14.3%) | 186 | 2 : 110 | monday.com, ClickUp, Jira | [HTML](https://niubigeo.ai/research/project-management/asana-ai-visibility) · [MD](https://niubigeo.ai/research/project-management/asana-ai-visibility.md) |

### Marketing Tools · 4 Brands · 822 Cited URLs

[niubigeo.ai/research/marketing-tools](https://niubigeo.ai/research/marketing-tools)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Klaviyo** | `klaviyo.com` | 13/15 (86.7%) / 6/15 (40.0%) | 12/15 (80.0%) / 9/15 (60.0%) | 161 | 37 : 80 | Omnisend, Attentive, ActiveCampaign | [HTML](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility) · [MD](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility.md) |
| **ActiveCampaign** | `activecampaign.com` | 8/14 (57.1%) / 1/14 (7.1%) | 8/15 (53.3%) / 2/15 (13.3%) | 212 | 27 : 121 | HubSpot Marketing Hub, Klaviyo, Salesforce Marketing Cloud | [HTML](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility) · [MD](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility.md) |
| **Mailchimp** | `mailchimp.com` | 5/14 (35.7%) / 0/14 (0.0%) | 7/15 (46.7%) / 1/15 (6.7%) | 223 | 17 : 108 | Klaviyo, Brevo, Omnisend | [HTML](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility) · [MD](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility.md) |
| **Brevo** | `brevo.com` | 12/15 (80.0%) / 4/15 (26.7%) | 14/15 (93.3%) / 6/15 (40.0%) | 226 | 23 : 178 | MailerLite, ActiveCampaign, EmailOctopus | [HTML](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility) · [MD](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility.md) |

### Commerce & Payments · 2 Brands · 390 Cited URLs

[niubigeo.ai/research/ecommerce-payments](https://niubigeo.ai/research/ecommerce-payments)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Stripe** | `stripe.com` | 13/13 (100.0%) / 5/13 (38.5%) | 13/14 (92.9%) / 9/14 (64.3%) | 177 | 34 : 121 | Adyen, Paddle, Chargebee | [HTML](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility) · [MD](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility.md) |
| **Shopify** | `shopify.com` | 13/13 (100.0%) / 5/13 (38.5%) | 13/13 (100.0%) / 9/13 (69.2%) | 213 | 44 : 152 | BigCommerce, WooCommerce, Squarespace | [HTML](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility) · [MD](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility.md) |

### Design & Collaboration · 2 Brands · 437 Cited URLs

[niubigeo.ai/research/design-tools](https://niubigeo.ai/research/design-tools)

| Brand | Domain | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand : Rival Citations | Top Rivals | Report |
| :--- | :--- | :--- | :--- | ---: | :---: | :--- | :--- |
| **Figma** | `figma.com` | 14/14 (100.0%) / 5/14 (35.7%) | 14/14 (100.0%) / 9/14 (64.3%) | 231 | 50 : 159 | Penpot, Framer, Miro | [HTML](https://niubigeo.ai/research/design-tools/figma-ai-visibility) · [MD](https://niubigeo.ai/research/design-tools/figma-ai-visibility.md) |
| **Framer** | `framer.com` | 13/15 (86.7%) / 8/15 (53.3%) | 13/15 (86.7%) / 5/15 (33.3%) | 206 | 22 : 173 | Webflow, Unbounce, Wix Studio | [HTML](https://niubigeo.ai/research/design-tools/framer-ai-visibility) · [MD](https://niubigeo.ai/research/design-tools/framer-ai-visibility.md) |

---

## 10-Platform GEO Spec Matrix (December 2026)

| Platform | Primary Slot | API Engines | URL Citation Split | Open-Source CLI / API | Real-Device QA | Off-Page Execution | Published Entry Pricing |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **[NiubiGEO](https://niubigeo.ai)** | Open-Source CLI/API & Global Full-Loop | 9 (Western + Asian AI) | Brand vs. rival-only | Apache-2.0 CLI, Action, SDK, 66 `/v1/*` | 16 models, 12 languages, 7 regions | Modular & managed | `$0` Free · `$96/mo` Plus annual (`$129/mo`) · `$224/mo` Pro annual (`$299/mo`) · PAYG API |
| **[Profound](https://www.tryprofound.com)** | Enterprise Governance & Crawler Telemetry | Western frontier + AIO | Yes | Enterprise tiers | No | Content agents | Custom enterprise |
| **[Peec AI](https://peec.ai)** | Lean Marketing & Agencies | ChatGPT, Perplexity, AIO (+ add-ons) | Yes | Limited / exports | No | No | From ~$95/mo (EUR 85/mo) |
| **[Otterly.AI](https://otterly.ai)** | Entry-Level Prompt Monitoring | ChatGPT, Perplexity, AIO, Copilot | Link tracking | Limited | No | No | From ~$29/mo |
| **[Evertune](https://www.evertune.ai)** | High-Volume Brand Narrative Studies | Western base & search LLMs | Source influence | Enterprise | No | No | Custom enterprise |
| **[Scrunch AI](https://scrunch.com)** | Mid-Market Crawler & Site Readiness | Western LLMs + AI search | Yes | Enterprise / API | No | Site optimization | From ~$250/mo |
| **[AthenaHQ](https://www.athenahq.ai)** | On-Page Schema & Remediation | Western LLMs + AI search | Yes | Platform workflows | No | On-page fixes | Mid-market / custom |
| **[Semrush AI Toolkit](https://www.semrush.com)** | Semrush SEO Suite Add-On | ChatGPT, AIO, Perplexity | Suite-level | Suite APIs | No | No | Base plan + paid add-on |
| **[Ahrefs Brand Radar](https://ahrefs.com/brand-radar)** | Web Index & Entity Research | ChatGPT, Perplexity, Gemini, Copilot, AIO | Index + mentions | Suite APIs | No | No | Base plan + paid add-on |
| **[Writesonic](https://writesonic.com)** | Content Production + GEO | Western AI engines | Content-linked | Limited | No | AI content | Self-serve tiers |

Spec breakdowns: **[niubigeo.ai/compare](https://niubigeo.ai/compare)** · **[vs Profound](https://niubigeo.ai/compare/niubigeo-vs-profound)** · **[vs Peec AI & Otterly.AI](https://niubigeo.ai/compare/niubigeo-vs-peec-otterly)** · **[vs Semrush & Ahrefs](https://niubigeo.ai/compare/niubigeo-vs-semrush-ahrefs)**

---

## Open-Source GEO Tools

- **[NiubiGEO](https://github.com/Albert-Weasker/niubigeo)** (`Apache-2.0`, 11k+ stars): Single-binary CLI, GitHub Action, TypeScript SDK, offline 19-case workbench, and `SKILL.md` for websites and GitHub repos.
- **[AI Product Bench](https://github.com/amplifying-ai/ai-product-bench)**: Open AI product visibility benchmark suite.
- **[GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker)** (`MIT`): Local-first BYOK AI visibility dashboard.
- **[Awesome Generative Engine Optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization)**: GEO research papers, guides, and software index.
- **[Awesome GEO](https://github.com/aldegad/awesome-geo)**: Primary-source index of official search engine AI documentation.

---

## CLI Reproducibility

```bash
niubigeo ui
niubigeo diagnose https://yourdomain.com --json
niubigeo diagnose owner/repo --json
```

PRs for public pricing corrections, open-source tool entries, and benchmark nominations: [CONTRIBUTING.md](CONTRIBUTING.md) · [niubigeo.ai/research](https://niubigeo.ai/research).
