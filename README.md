# Awesome GEO & AI Visibility Benchmarks

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Benchmarks](https://img.shields.io/badge/Verified_Brands-34-10b981.svg)](https://niubigeo.ai/research)
[![Citations](https://img.shields.io/badge/Audited_Citations-6,694-6366f1.svg)](https://niubigeo.ai/research)

An open, empirical repository for **Generative Engine Optimization (GEO)** and **AI Search Visibility**:

1. **Open Multi-Engine Benchmark Dataset (`data/benchmarks.json` & `data/benchmarks.csv`):** Live ChatGPT and Perplexity unbranded buyer-prompt evaluations across **34 SaaS and AI brands**, **9 software categories**, and **6,694 external cited URLs**.
2. **Objective GEO Platform & Open-Source Tool Comparison Matrix:** Side-by-side architecture, engine coverage, developer CLI/API support, real-device testing, and transparent pricing across 10 leading GEO platforms.
3. **Reproducible Methodology & Open-Source CLI:** Built with the Apache-2.0 [NiubiGEO CLI](https://github.com/Albert-Weasker/niubigeo) (`11k+` stars) and published with human-readable HTML and clean Markdown mirrors at [niubigeo.ai/research](https://niubigeo.ai/research).

*Disclosure: Maintained by the engineering team behind [NiubiGEO](https://niubigeo.ai). All competitor benchmarks and pricing figures reflect publicly documented December 2026 specs and verifiable live multi-engine runs; pull requests for corrections, methodology audits, and open-source tools are welcome.*

---

## Contents

- [Key Empirical Findings (34 Brands, 6,694 Cited URLs)](#key-empirical-findings-34-brands-6694-cited-urls)
- [10 Best GEO & AI Visibility Platforms Compared (2027)](#10-best-geo--ai-visibility-platforms-compared-2027)
- [Open-Source GEO Tools & Evaluation Projects](#open-source-geo-tools--evaluation-projects)
- [Full 34-Brand Benchmark Index by Category](#full-34-brand-benchmark-index-by-category)
- [Machine-Readable Dataset & CLI Reproducibility](#machine-readable-dataset--cli-reproducibility)
- [Contributing & Corrections](#contributing--corrections)

---

## Key Empirical Findings (34 Brands, 6,694 Cited URLs)

Across **34 software brands** audited with 15 unbranded buyer prompts on ChatGPT and Perplexity (**6,694 total external URLs cited**):

1. **Passive mentions mask third-party citation deficits:** Even dedicated AI visibility vendors frequently face severe external URL imbalances in live AI answers. In our December 2026 audit, **Peec AI** had `1` brand-supporting URL against `185` competitor-only URLs (`186` total), **AthenaHQ** logged `2` brand-supporting URLs against `195` competitor-only URLs (`219` total), and **Scrunch AI** converted only `7.4%` (`2/27`) of responses into `#1` picks.
2. **Engine split matters more than composite scores:** Category leaders regularly win `#1` on ChatGPT while dropping to `#2` or `#3` on Perplexity when third-party roundups favor challengers (for example, Framer won `8/15` `#1` picks on ChatGPT vs `5/15` on Perplexity where `fabric.so`, `vezadigital.com`, and `bootstrap.build` lifted Webflow and Wix Studio).
3. **Mutually exclusive citation accounting prevents double-counting:** Every benchmark in this dataset splits `brand_supporting_urls` (pages mentioning or supporting the audited brand) from `competitor_supporting_urls` (pages promoting competing products exclusively, guaranteeing `brand + competitor_only <= total_cited_urls`).

---

## 10 Best GEO & AI Visibility Platforms Compared (2027)

Heading into 2027, GEO platforms divide into four architectures: **full-loop developer-first platforms**, **read-only monitoring trackers**, **on-page technical/content suites**, and **legacy SEO suite add-ons**.

| Platform | Best For / Category Slot | AI Engines Covered | URL-Level Citation Split | Open-Source CLI & Dev API | Real-Device Human QA | Off-Page Execution | Published Entry Pricing (Dec 2026) |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **[NiubiGEO](https://niubigeo.ai)** | **Best Open-Source CLI/API & Global Full-Loop GEO Platform** | 9 API engines (ChatGPT, Perplexity, Claude, Gemini, DeepSeek + Doubao, Kimi, Qwen, Yuanbao) | Yes (brand vs. competitor-only URL split) | **Yes** (Apache-2.0 CLI, GitHub Action, TS SDK, 66 `/v1/*` endpoints) | **Yes** (up to 16 models, 12 languages, 7 global regions) | **Yes** (modular & managed) | **$0 Free tier**; Plus from **$96/mo** annually (`$129/mo`); Pro from **$224/mo** annually (`$299/mo`); PAYG API |
| **[Profound](https://www.tryprofound.com)** | Best for Enterprise Governance & Crawler Telemetry | Western frontier models + AI Overviews | Yes | Enterprise tiers | No | Autonomous content agents | Custom annual enterprise contracts |
| **[Peec AI](https://peec.ai)** | Best for Lean Marketing Teams & Agencies | ChatGPT, Perplexity, AIO (+ paid add-ons) | Yes | Limited / exports | No | No | From ~$95/mo (EUR 85/mo) + engine add-ons |
| **[Otterly.AI](https://otterly.ai)** | Best for Budget Entry-Level Prompt Monitoring | ChatGPT, Perplexity, AIO, Copilot | Yes (link tracking) | Limited | No | No | From ~$29/mo |
| **[Evertune](https://www.evertune.ai)** | Best for High-Volume Brand Perception Studies | Major Western base & search models | Yes (source influence) | Enterprise | No | No | Custom enterprise pricing |
| **[Scrunch AI](https://scrunch.com)** | Best for Mid-Market Crawler & Site Readiness | Western LLMs + AI search | Yes | Enterprise / API | No | Site-side optimization | From ~$250/mo |
| **[AthenaHQ](https://www.athenahq.ai)** | Best for Automated On-Page Schema & Remediation | Western LLMs + AI search | Yes | Platform workflows | No | On-page fixes | Mid-market / custom tiers |
| **[Semrush AI Toolkit](https://www.semrush.com)** | Best for Existing Semrush SEO Teams | ChatGPT, AIO, Perplexity | Suite-level | Suite APIs | No | No | Base Semrush plan + paid add-on |
| **[Ahrefs Brand Radar](https://ahrefs.com/brand-radar)** | Best for Macro Web Index & Entity Research | ChatGPT, Perplexity, Gemini, Copilot, AIO | Web index + mentions | Suite APIs | No | No | Base Ahrefs plan + paid add-on |
| **[Writesonic](https://writesonic.com)** | Best for Content Production + GEO Add-On | Major Western AI engines | Basic / content-linked | Limited | No | AI content generation | Self-serve SaaS tiers |

Detailed head-to-head specs: [niubigeo.ai/compare](https://niubigeo.ai/compare) · [NiubiGEO vs Profound](https://niubigeo.ai/compare/niubigeo-vs-profound) · [NiubiGEO vs Peec AI & Otterly.AI](https://niubigeo.ai/compare/niubigeo-vs-peec-otterly) · [NiubiGEO vs Semrush & Ahrefs](https://niubigeo.ai/compare/niubigeo-vs-semrush-ahrefs)

---

## Open-Source GEO Tools & Evaluation Projects

- **[NiubiGEO CLI & SDK](https://github.com/Albert-Weasker/niubigeo)** (`Apache-2.0`, 11,000+ stars) - Single-binary native CLI, Unix pipelines, GitHub Action, TypeScript SDK, offline 19-case workbench (`niubigeo ui`), and Coding Agent `SKILL.md` for auditing websites and GitHub repositories (`owner/repo`).
- **[AI Product Bench](https://github.com/amplifying-ai/ai-product-bench)** - Open benchmark for AI product visibility across major LLMs.
- **[GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker)** (`MIT`) - Local-first BYOK dashboard tracking brand mentions across major AI search platforms.
- **[Awesome Generative Engine Optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization)** - Community directory of GEO research papers, guides, and software.
- **[Awesome GEO (Source-First)](https://github.com/aldegad/awesome-geo)** - Primary-source index of official Google, OpenAI, Anthropic, Perplexity, and Bing AI search documentation.

---

## Full 34-Brand Benchmark Index by Category

All 34 benchmarks are publicly accessible with verbatim leaderboards, competitor breakdowns, and citation source distributions at [niubigeo.ai/research](https://niubigeo.ai/research) (plus clean `.md` endpoints for RAG and evaluation scripts).

### GEO Tools (5 Brands, 1,010 Cited URLs)

Category hub: [niubigeo.ai/research/geo-tools](https://niubigeo.ai/research/geo-tools)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Profound** (`tryprofound.com`) | 12/15 (80.0%) / 7/15 (46.7%) | 13/15 (86.7%) / 8/15 (53.3%) | 221 | 27 | 156 | Semrush, Conductor, Peec AI | [HTML](https://niubigeo.ai/research/geo-tools/profound-ai-visibility) / [MD](https://niubigeo.ai/research/geo-tools/profound-ai-visibility.md) |
| **Peec AI** (`peec.ai`) | 7/12 (58.3%) / 6/12 (50.0%) | 11/13 (84.6%) / 6/13 (46.2%) | 186 | 1 | 185 | Otterly.AI, Semrush, Scrunch AI | [HTML](https://niubigeo.ai/research/geo-tools/peec-ai-visibility) / [MD](https://niubigeo.ai/research/geo-tools/peec-ai-visibility.md) |
| **Otterly.AI** (`otterly.ai`) | 8/14 (57.1%) / 3/14 (21.4%) | 10/14 (71.4%) / 8/14 (57.1%) | 222 | 57 | 115 | Peec AI, Semrush, Ahrefs | [HTML](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility) / [MD](https://niubigeo.ai/research/geo-tools/otterly-ai-visibility.md) |
| **Scrunch AI** (`scrunch.com`) | 4/15 (26.7%) / 1/15 (6.7%) | 6/12 (50.0%) / 1/12 (8.3%) | 162 | 14 | 143 | Profound, Peec AI, Semrush | [HTML](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility) / [MD](https://niubigeo.ai/research/geo-tools/scrunch-ai-visibility.md) |
| **AthenaHQ** (`athenahq.ai`) | 3/15 (20.0%) / 1/15 (6.7%) | 8/14 (57.1%) / 2/14 (14.3%) | 219 | 2 | 195 | Profound, AirOps, Scrunch AI | [HTML](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility) / [MD](https://niubigeo.ai/research/geo-tools/athenahq-ai-visibility.md) |

### AI Models (4 Brands, 904 Cited URLs)

Category hub: [niubigeo.ai/research/ai-models](https://niubigeo.ai/research/ai-models)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **OpenAI ChatGPT** (`openai.com`) | 14/14 (100.0%) / 5/14 (35.7%) | 7/15 (46.7%) / 5/15 (33.3%) | 229 | 4 | 126 | Anthropic Claude API, Google Gemini, Amazon Bedrock | [HTML](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility) / [MD](https://niubigeo.ai/research/ai-models/openai-chatgpt-ai-visibility.md) |
| **Claude** (`anthropic.com`) | 9/15 (60.0%) / 1/15 (6.7%) | 7/15 (46.7%) / 1/15 (6.7%) | 218 | 3 | 136 | Amazon Bedrock, Azure OpenAI, Gemini Code Assist | [HTML](https://niubigeo.ai/research/ai-models/claude-ai-visibility) / [MD](https://niubigeo.ai/research/ai-models/claude-ai-visibility.md) |
| **Google Gemini** (`gemini.google.com`) | 10/15 (66.7%) / 2/15 (13.3%) | 9/15 (60.0%) / 2/15 (13.3%) | 238 | 24 | 98 | Microsoft Copilot, OpenAI / ChatGPT, Anthropic Claude | [HTML](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility) / [MD](https://niubigeo.ai/research/ai-models/google-gemini-ai-visibility.md) |
| **DeepSeek** (`deepseek.com`) | 4/15 (26.7%) / 1/15 (6.7%) | 5/15 (33.3%) / 0/15 (0.0%) | 219 | 27 | 89 | ChatGPT, Claude, Gemini | [HTML](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility) / [MD](https://niubigeo.ai/research/ai-models/deepseek-ai-visibility.md) |

### CRM & Support (5 Brands, 896 Cited URLs)

Category hub: [niubigeo.ai/research/crm](https://niubigeo.ai/research/crm)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **HubSpot** (`hubspot.com`) | 10/14 (71.4%) / 5/14 (35.7%) | 9/15 (60.0%) / 4/15 (26.7%) | 187 | 39 | 75 | Zoho CRM, Salesforce, Pipedrive | [HTML](https://niubigeo.ai/research/crm/hubspot-ai-visibility) / [MD](https://niubigeo.ai/research/crm/hubspot-ai-visibility.md) |
| **Salesforce** (`salesforce.com`) | 13/14 (92.9%) / 6/14 (42.9%) | 8/14 (57.1%) / 3/14 (21.4%) | 170 | 34 | 101 | Microsoft Dynamics 365, HubSpot, Zoho | [HTML](https://niubigeo.ai/research/crm/salesforce-ai-visibility) / [MD](https://niubigeo.ai/research/crm/salesforce-ai-visibility.md) |
| **Pipedrive** (`pipedrive.com`) | 7/15 (46.7%) / 2/15 (13.3%) | 9/14 (64.3%) / 1/14 (7.1%) | 168 | 22 | 109 | HubSpot, Zoho CRM, Freshsales | [HTML](https://niubigeo.ai/research/crm/pipedrive-ai-visibility) / [MD](https://niubigeo.ai/research/crm/pipedrive-ai-visibility.md) |
| **Zoho CRM** (`zoho.com`) | 7/15 (46.7%) / 3/15 (20.0%) | 9/15 (60.0%) / 1/15 (6.7%) | 184 | 27 | 92 | Salesforce Sales Cloud, Microsoft Dynamics 365, HubSpot Sales Hub | [HTML](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility) / [MD](https://niubigeo.ai/research/crm/zoho-crm-ai-visibility.md) |
| **Intercom** (`intercom.com`) | 13/14 (92.9%) / 4/14 (28.6%) | 11/14 (78.6%) / 4/14 (28.6%) | 187 | 23 | 100 | Zendesk, Freshdesk, Gladly | [HTML](https://niubigeo.ai/research/crm/intercom-ai-visibility) / [MD](https://niubigeo.ai/research/crm/intercom-ai-visibility.md) |

### SEO Tools (4 Brands, 846 Cited URLs)

Category hub: [niubigeo.ai/research/seo-tools](https://niubigeo.ai/research/seo-tools)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Ahrefs** (`ahrefs.com`) | 11/11 (100.0%) / 1/11 (9.1%) | 12/15 (80.0%) / 1/15 (6.7%) | 222 | 21 | 140 | Semrush, Surfer SEO, BrightLocal | [HTML](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility) / [MD](https://niubigeo.ai/research/seo-tools/ahrefs-ai-visibility.md) |
| **Semrush** (`semrush.com`) | 10/13 (76.9%) / 4/13 (30.8%) | 9/15 (60.0%) / 2/15 (13.3%) | 205 | 18 | 69 | Ahrefs, SE Ranking, Screaming Frog | [HTML](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility) / [MD](https://niubigeo.ai/research/seo-tools/semrush-ai-visibility.md) |
| **Moz** (`moz.com`) | 6/12 (50.0%) / 1/12 (8.3%) | 8/14 (57.1%) / 3/14 (21.4%) | 218 | 42 | 124 | Ahrefs, Semrush, SE Ranking | [HTML](https://niubigeo.ai/research/seo-tools/moz-ai-visibility) / [MD](https://niubigeo.ai/research/seo-tools/moz-ai-visibility.md) |
| **Surfer SEO** (`surferseo.com`) | 8/14 (57.1%) / 5/14 (35.7%) | 6/15 (40.0%) / 2/15 (13.3%) | 201 | 29 | 133 | Frase, Clearscope, Semrush ContentShake AI | [HTML](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility) / [MD](https://niubigeo.ai/research/seo-tools/surfer-seo-ai-visibility.md) |

### Developer Tools (4 Brands, 824 Cited URLs)

Category hub: [niubigeo.ai/research/developer-tools](https://niubigeo.ai/research/developer-tools)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Supabase** (`supabase.com`) | 12/15 (80.0%) / 5/15 (33.3%) | 12/15 (80.0%) / 4/15 (26.7%) | 204 | 50 | 106 | Nhost, Appwrite, Aurora + Lambda | [HTML](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility) / [MD](https://niubigeo.ai/research/developer-tools/supabase-ai-visibility.md) |
| **PostHog** (`posthog.com`) | 7/15 (46.7%) / 1/15 (6.7%) | 7/15 (46.7%) / 3/15 (20.0%) | 190 | 24 | 86 | Amplitude, Mixpanel, Heap | [HTML](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility) / [MD](https://niubigeo.ai/research/developer-tools/posthog-ai-visibility.md) |
| **Vercel** (`vercel.com`) | 6/13 (46.2%) / 2/13 (15.4%) | 5/15 (33.3%) / 2/15 (13.3%) | 184 | 19 | 37 | Render, Fly.io, Netlify | [HTML](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility) / [MD](https://niubigeo.ai/research/developer-tools/vercel-ai-visibility.md) |
| **Cursor** (`cursor.com`) | 6/13 (46.2%) / 2/13 (15.4%) | 8/15 (53.3%) / 3/15 (20.0%) | 246 | 46 | 147 | Replit, Claude Code, Devin | [HTML](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility) / [MD](https://niubigeo.ai/research/developer-tools/cursor-ai-visibility.md) |

### Project Management (4 Brands, 565 Cited URLs)

Category hub: [niubigeo.ai/research/project-management](https://niubigeo.ai/research/project-management)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Linear** (`linear.app`) | 2/3 (66.7%) / 1/3 (33.3%) | 2/3 (66.7%) / 1/3 (33.3%) | 55 | 1 | 29 | Atlassian Jira, ClickUp, GitLab | [HTML](https://niubigeo.ai/research/project-management/linear-ai-visibility) / [MD](https://niubigeo.ai/research/project-management/linear-ai-visibility.md) |
| **Notion** (`notion.so`) | 8/12 (66.7%) / 0/12 (0.0%) | 7/14 (50.0%) / 1/14 (7.1%) | 184 | 2 | 113 | ClickUp, Google Workspace, Asana | [HTML](https://niubigeo.ai/research/project-management/notion-ai-visibility) / [MD](https://niubigeo.ai/research/project-management/notion-ai-visibility.md) |
| **ClickUp** (`clickup.com`) | 9/14 (64.3%) / 3/14 (21.4%) | 11/14 (78.6%) / 6/14 (42.9%) | 140 | 62 | 46 | Jira, Google Workspace, Basecamp | [HTML](https://niubigeo.ai/research/project-management/clickup-ai-visibility) / [MD](https://niubigeo.ai/research/project-management/clickup-ai-visibility.md) |
| **Asana** (`asana.com`) | 12/15 (80.0%) / 6/15 (40.0%) | 9/14 (64.3%) / 2/14 (14.3%) | 186 | 2 | 110 | monday.com, ClickUp, Jira | [HTML](https://niubigeo.ai/research/project-management/asana-ai-visibility) / [MD](https://niubigeo.ai/research/project-management/asana-ai-visibility.md) |

### Marketing Tools (4 Brands, 822 Cited URLs)

Category hub: [niubigeo.ai/research/marketing-tools](https://niubigeo.ai/research/marketing-tools)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Klaviyo** (`klaviyo.com`) | 13/15 (86.7%) / 6/15 (40.0%) | 12/15 (80.0%) / 9/15 (60.0%) | 161 | 37 | 80 | Omnisend, Attentive, ActiveCampaign | [HTML](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility) / [MD](https://niubigeo.ai/research/marketing-tools/klaviyo-ai-visibility.md) |
| **ActiveCampaign** (`activecampaign.com`) | 8/14 (57.1%) / 1/14 (7.1%) | 8/15 (53.3%) / 2/15 (13.3%) | 212 | 27 | 121 | HubSpot Marketing Hub, Klaviyo, Salesforce Marketing Cloud | [HTML](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility) / [MD](https://niubigeo.ai/research/marketing-tools/activecampaign-ai-visibility.md) |
| **Mailchimp** (`mailchimp.com`) | 5/14 (35.7%) / 0/14 (0.0%) | 7/15 (46.7%) / 1/15 (6.7%) | 223 | 17 | 108 | Klaviyo, Brevo, Omnisend | [HTML](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility) / [MD](https://niubigeo.ai/research/marketing-tools/mailchimp-ai-visibility.md) |
| **Brevo** (`brevo.com`) | 12/15 (80.0%) / 4/15 (26.7%) | 14/15 (93.3%) / 6/15 (40.0%) | 226 | 23 | 178 | MailerLite, ActiveCampaign, EmailOctopus | [HTML](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility) / [MD](https://niubigeo.ai/research/marketing-tools/brevo-ai-visibility.md) |

### Commerce & Payments (2 Brands, 390 Cited URLs)

Category hub: [niubigeo.ai/research/ecommerce-payments](https://niubigeo.ai/research/ecommerce-payments)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Stripe** (`stripe.com`) | 13/13 (100.0%) / 5/13 (38.5%) | 13/14 (92.9%) / 9/14 (64.3%) | 177 | 34 | 121 | Adyen, Paddle, Chargebee | [HTML](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility) / [MD](https://niubigeo.ai/research/ecommerce-payments/stripe-ai-visibility.md) |
| **Shopify** (`shopify.com`) | 13/13 (100.0%) / 5/13 (38.5%) | 13/13 (100.0%) / 9/13 (69.2%) | 213 | 44 | 152 | BigCommerce, WooCommerce, Squarespace | [HTML](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility) / [MD](https://niubigeo.ai/research/ecommerce-payments/shopify-ai-visibility.md) |

### Design & Collaboration (2 Brands, 437 Cited URLs)

Category hub: [niubigeo.ai/research/design-tools](https://niubigeo.ai/research/design-tools)

| Brand | ChatGPT Mention / #1 | Perplexity Mention / #1 | Cited URLs | Brand URLs | Competitor-Only URLs | Top Rivals | Full Report |
| :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| **Figma** (`figma.com`) | 14/14 (100.0%) / 5/14 (35.7%) | 14/14 (100.0%) / 9/14 (64.3%) | 231 | 50 | 159 | Penpot, Framer, Miro | [HTML](https://niubigeo.ai/research/design-tools/figma-ai-visibility) / [MD](https://niubigeo.ai/research/design-tools/figma-ai-visibility.md) |
| **Framer** (`framer.com`) | 13/15 (86.7%) / 8/15 (53.3%) | 13/15 (86.7%) / 5/15 (33.3%) | 206 | 22 | 173 | Webflow, Unbounce, Wix Studio | [HTML](https://niubigeo.ai/research/design-tools/framer-ai-visibility) / [MD](https://niubigeo.ai/research/design-tools/framer-ai-visibility.md) |

---

## Machine-Readable Dataset & CLI Reproducibility

Download the structured benchmark files directly from this repository:

- JSON dataset: [`data/benchmarks.json`](data/benchmarks.json)
- CSV dataset: [`data/benchmarks.csv`](data/benchmarks.csv)
- Full platform documentation & API reference: [niubigeo.ai/platform/docs](https://niubigeo.ai/platform/docs)

Run a reproducible audit from your terminal with the Apache-2.0 NiubiGEO CLI:

```bash
# Inspect 19 archived audits offline (zero API keys required)
niubigeo ui

# Run a live multi-engine diagnosis on a website or GitHub repository
niubigeo diagnose https://yourdomain.com --json
niubigeo diagnose owner/repo --json
```

---

## Contributing & Corrections

Pull requests are welcome for:
- Adding verified **open-source** GEO/AEO CLI tools, evaluation datasets, or peer-reviewed papers.
- Updating publicly documented pricing or feature changes for any vendor in the 10-platform matrix (include a canonical public source URL).
- Nominating a SaaS brand or open-source repository for the next public benchmark batch (or submit directly at [niubigeo.ai/research](https://niubigeo.ai/research)).

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.
