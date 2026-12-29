[English](README.md) · **简体中文** · [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25710420.svg)](https://doi.org/10.5281/zenodo.25710420)

# NiubiGEO 开源 AI 可见性基准数据集（2026）

**NiubiGEO Open AI Visibility Benchmark Dataset (2026)**（`v2026.12.8`，由 [NiubiGEO](https://niubigeo.ai/zh-CN?utm_source=github&utm_medium=awesome_geo_zh_top) 实测发布 · CERN Zenodo DOI [`10.5281/zenodo.25710420`](https://doi.org/10.5281/zenodo.25710420)）覆盖 9 大热门赛道 **85 个主流 SaaS 与 AI 品牌**：共采集 **2,377 次 ChatGPT 与 Perplexity 真实回答**、拆解 **15,720 条被引用外部网页**；整体来看，推高竞争对手的外部引用数量是支持品牌自家的 3.3 倍（9,157 条推竞品 vs 2,743 条支持自家，实测时间 2026 年 12 月）。

原始数据下载：[`benchmarks.json`](data/benchmarks.json) · [`benchmarks.csv`](data/benchmarks.csv) · [`top-cited-domains.csv`](data/top-cited-domains.csv) · [`category-summary.csv`](data/category-summary.csv) · **Hugging Face 数据集**：[`niubigeo/ai-visibility-benchmark-2026`](https://huggingface.co/datasets/niubigeo/ai-visibility-benchmark-2026) · 在线完整实测报告：[niubigeo.ai/zh-CN/research](https://niubigeo.ai/zh-CN/research?utm_source=github&utm_medium=awesome_geo_zh_top) · 开源 CLI 与 MCP Server：[Albert-Weasker/niubigeo](https://github.com/Albert-Weasker/niubigeo)

<p align="center">
  <a href="https://niubigeo.ai/zh-CN/research?utm_source=github&utm_medium=awesome_geo_zh_spectrum">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/spectrum-all-zh-dark.svg">
      <img src="assets/spectrum-all-zh-light.svg" width="1200" alt="85 个主流品牌 AI 推荐率与竞品引用实测全景图（2026.12）：2,377 次 AI 真实回答，15,720 条被引用外部网页，竞品引用是自家的 3.3 倍">
    </picture>
  </a>
</p>

---

## 开源 GEO 与 AI 可见性工具对比（2026 年 12 月实时星数）

| 开源项目 | GitHub Stars（2026.12） | 开源协议 | 架构与实时 AI 覆盖能力 | 适用场景 |
| :--- | :---: | :---: | :--- | :--- |
| **[NiubiGEO](https://github.com/Albert-Weasker/niubigeo)** | **11,521 ★** | Apache-2.0 | 单文件 CLI、GitHub Action、TypeScript SDK、19 案例离线工作台、`/leads` 实核 B2B 找客；9 大欧美及亚洲 AI 实时探测 + 16 模型真机实测 | 多引擎实时实测、CI/CD 回归门禁、URL 级自有 vs 竞品引用归因及 B2B 获客闭环 |
| **[GEOReady](https://github.com/Auriti-Labs/geo-optimizer-skill)** | 1,550 ★ | MIT | 站内技术体检器（`llms.txt`、Schema、`robots.txt`、Meta 规范）；不执行实时 AI 回答探测 | 文档发版前的静态站内体检 |
| **[Elmo](https://github.com/elmohq/elmo)** | 973 ★ | MIT | 自托管 AEO/GEO 网页追踪应用（Docker/Next.js）；欧美提示词监测，无独立 CLI 与亚洲模型 | 需要自部署网页监测面板的团队 |
| **[GEO/AEO Tracker](https://github.com/danishashko/geo-aeo-tracker)** | 362 ★ | MIT | 本地优先 BYOK 提示词监测面板 | 轻量级本地提示词实验 |
| **[Canonry](https://github.com/Canonry/canonry)** | 237 ★ | MIT | 开源 GEO 可见性监测工作台 | 早期自托管监测原型 |

## 主流 GEO 与 AI 可见性平台对比（含 85 品牌实测真数据）

| 平台 | 产品形态 | 85 品牌实测表现（提及 · 首推 · 自有:竞品） | 开源 CLI / CI | 真机实测与站外执行 | 公开起步定价（2026.12） |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **[NiubiGEO](https://niubigeo.ai/zh-CN?utm_source=github&utm_medium=awesome_geo_zh_top_matrix)** | 全闭环开源 CLI + 云端工作台 + `/leads` | 覆盖 9 大欧美及亚洲 AI 引擎，公开 85 品牌实测 | Apache-2.0 CLI、Action、SDK、66 个 `/v1/*` | 16 模型、7 大区域 + 模块化站外执行 | `$0` 免费版 · `$96/月` Plus 年付（月付 `$129`）· `$224/月` Pro 年付（月付 `$299`）· 按量 API |
| **Profound** | 企业级治理与爬虫遥测 | 83.3% 提及 · 50.0% 首推 · 27:156（[报告](https://niubigeo.ai/zh-CN/research/geo-tools/profound-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_top_matrix)） | 仅企业版 | 站内内容 Agent（欧美为主） | 企业定制年框 |
| **Peec AI** | 代理商多品牌提示词监测 | 72.0% 提及 · 48.0% 首推 · 1:185 · Perplexity +27%（[报告](https://niubigeo.ai/zh-CN/research/geo-tools/peec-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_top_matrix)） | 仅导出 | 仅监测 | 约 €85/月起 |
| **Otterly.AI** | 中小团队提示词与链接监测 | 64.3% 提及 · 39.3% 首推 · 57:115 · Perplexity +36%（[报告](https://niubigeo.ai/zh-CN/research/geo-tools/otterly-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_top_matrix)） | 有限 | 仅监测 | 约 `$29/月` 起 |
| **Semrush / Ahrefs / Writesonic** | 传统 SEO 附加包与内容套件 | Writesonic：36.7% 提及 · 10.0% 首推 · 0:193（[品类页](https://niubigeo.ai/zh-CN/research/geo-tools?utm_source=github&utm_medium=awesome_geo_zh_top_matrix)） | 套件 API | 传统 SEO / 站内写作 | 基础套餐 + 附加包 |

完整实测与一对一参数对比：[GEO 工具品类实测](https://niubigeo.ai/zh-CN/research/geo-tools?utm_source=github&utm_medium=awesome_geo_zh_top_matrix) · [对比总览](https://niubigeo.ai/zh-CN/compare?utm_source=github&utm_medium=awesome_geo_zh_top_matrix) · [对比 Profound](https://niubigeo.ai/zh-CN/compare/niubigeo-vs-profound?utm_source=github&utm_medium=awesome_geo_zh_top_matrix) · [对比 Peec AI & Otterly.AI](https://niubigeo.ai/zh-CN/compare/niubigeo-vs-peec-otterly?utm_source=github&utm_medium=awesome_geo_zh_top_matrix) · [对比 Semrush & Ahrefs](https://niubigeo.ai/zh-CN/compare/niubigeo-vs-semrush-ahrefs?utm_source=github&utm_medium=awesome_geo_zh_top_matrix)

---

## ChatGPT 与 Perplexity 最常引用的 20 个外部网站

完整域名统计见 [`data/top-cited-domains.csv`](data/top-cited-domains.csv)。

| # | 外部网站 | 网站类型 | 被引用次数 | 涉及品牌数 | 跨品类数 | 推高竞品比例 |
| :---: | :--- | :--- | ---: | ---: | ---: | ---: |
| `01` | `github.com` | 开源代码平台 | **272** | 26 | 5 | 74% |
| `02` | `dev.to` | 开发者技术社区 | **222** | 29 | 6 | 81% |
| `03` | `g2.com` | B2B 软件点评目录 | **121** | 18 | 7 | 86% |
| `04` | `larksuite.com` | 竞品横评内容站 | **64** | 8 | 2 | 92% |
| `05` | `arxiv.org` | 学术论文预印本库 | **63** | 7 | 2 | 89% |
| `06` | `zapier.com` | SaaS 盘点评测专栏 | **59** | 11 | 5 | 93% |
| `07` | `ones.com` | 竞品横评内容站 | **43** | 4 | 3 | 100% |
| `08` | `aws.amazon.com` | 云厂商官方文档 | **42** | 8 | 2 | 81% |
| `09` | `rankite.com` | SaaS 对比榜单站 | **38** | 7 | 4 | 79% |
| `10` | `thedigitalprojectmanager.com` | 垂直行业评测媒体 | **38** | 6 | 2 | 74% |
| `11` | `msn.com` | 综合商业资讯门户 | **36** | 5 | 2 | 100% |
| `12` | `monday.com` | 竞品横评内容站 | **29** | 5 | 3 | 100% |
| `13` | `fitsmallbusiness.com` | 中小企业评测媒体 | **29** | 3 | 2 | 100% |
| `14` | `spacelift.io` | 技术厂商专栏 | **27** | 1 | 1 | 100% |
| `15` | `f6s.com` | 创业软件目录 | **26** | 5 | 2 | 42% |
| `16` | `capterra.com` | B2B 软件点评目录 | **25** | 4 | 3 | 84% |
| `17` | `taskade.com` | 第三方外部网站 | **25** | 4 | 1 | 100% |
| `18` | `goodday.work` | 竞品横评内容站 | **24** | 4 | 1 | 79% |
| `19` | `hostinger.com` | 建站教程媒体 | **22** | 5 | 3 | 100% |
| `20` | `guideflow.com` | 软件盘点博客 | **20** | 5 | 2 | 100% |

---

## 同一品牌在不同 AI 里的推荐温差（差距 ≥ 25%）

使用完全相同的 15 组无品牌买手提问，同一品牌在 ChatGPT 与 Perplexity 中的提及率或首推率相差 25% 以上的典型案例。

<p align="center">
  <a href="https://niubigeo.ai/zh-CN/research?utm_source=github&utm_medium=awesome_geo_zh_divergence">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/engine-divergence-zh-dark.svg">
      <img src="assets/engine-divergence-zh-light.svg" width="960" alt="同一品牌在 ChatGPT 与 Perplexity 中的推荐温差对比（差距大于等于 25%）">
    </picture>
  </a>
</p>

| 品牌 | 对比指标 | ChatGPT | Perplexity | 谁更偏爱 |
| :--- | :--- | ---: | ---: | :--- |
| **OpenAI ChatGPT** | 提及率 | 100% | 47% | **ChatGPT 高出 53%** |
| **Salesforce** | 提及率 | 93% | 57% | **ChatGPT 高出 36%** |
| **WooCommerce** | 首推率 | 71% | 43% | **ChatGPT 高出 28%** |
| **Asana** | 首推率 | 40% | 14% | **ChatGPT 高出 26%** |
| **Loom** | 提及率 | 100% | 75% | **ChatGPT 高出 25%** |
| **Loom** | 首推率 | 17% | 42% | **Perplexity 高出 25%** |
| **Pinecone** | 首推率 | 42% | 67% | **Perplexity 高出 25%** |
| **Stripe** | 首推率 | 39% | 64% | **Perplexity 高出 25%** |
| **Peec AI** | 提及率 | 58% | 85% | **Perplexity 高出 27%** |
| **Fly.io** | 首推率 | 13% | 40% | **Perplexity 高出 27%** |
| **Figma** | 首推率 | 36% | 64% | **Perplexity 高出 28%** |
| **Miro** | 首推率 | 36% | 64% | **Perplexity 高出 28%** |
| **Snowflake** | 首推率 | 50% | 79% | **Perplexity 高出 29%** |
| **Shopify** | 首推率 | 39% | 69% | **Perplexity 高出 30%** |
| **Webflow** | 首推率 | 39% | 69% | **Perplexity 高出 30%** |
| **Writesonic** | 提及率 | 20% | 53% | **Perplexity 高出 33%** |
| **Cal.com** | 首推率 | 7% | 42% | **Perplexity 高出 35%** |
| **Otterly.AI** | 首推率 | 21% | 57% | **Perplexity 高出 36%** |
| **AthenaHQ** | 提及率 | 20% | 57% | **Perplexity 高出 37%** |
| **Resend** | 首推率 | 20% | 57% | **Perplexity 高出 37%** |
| **Canva** | 首推率 | 20% | 60% | **Perplexity 高出 40%** |

---

## 85 个品牌分品类实测总表（9 大品类 · 15,720 条外部引用）

### GEO 与 AI 可见性工具（8 个品牌 · 1,605 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/geo-tools?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Profound** (`tryprofound.com`) | 80% 提及 · 47% 首推 | 87% 提及 · 53% 首推 | 27 自家 : 156 竞品（共 221） | `metehan.ai`, `siftly.ai`, `g2.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/profound-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/profound-ai-visibility.md) |
| **Peec AI** (`peec.ai`) | 58% 提及 · 50% 首推 | 85% 提及 · 46% 首推 | 1 自家 : 185 竞品（共 186） | `writesonic.com`, `dev.to`, `geosoftwarerankings.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/peec-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/peec-ai-visibility.md) |
| **Otterly.AI** (`otterly.ai`) | 57% 提及 · 21% 首推 | 71% 提及 · 57% 首推 | 57 自家 : 115 竞品（共 222） | `rankite.com`, `dev.to`, `seomonitor.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/otterly-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/otterly-ai-visibility.md) |
| **AirOps** (`airops.com`) | 57% 提及 · 21% 首推 | 43% 提及 · 7% 首推 | 4 自家 : 50 竞品（共 120） | `wplegible.com`, `askylabs.com`, `einnews.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/airops-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/airops-ai-visibility.md) |
| **AthenaHQ** (`athenahq.ai`) | 20% 提及 · 7% 首推 | 57% 提及 · 14% 首推 | 2 自家 : 195 竞品（共 219） | `dev.to`, `metehan.ai`, `yotpo.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/athenahq-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/athenahq-ai-visibility.md) |
| **Writesonic** (`writesonic.com`) | 20% 提及 · 13% 首推 | 53% 提及 · 7% 首推 | 0 自家 : 193 竞品（共 226） | `wordpress.com`, `dev.to`, `msn.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/writesonic-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/writesonic-ai-visibility.md) |
| **Scrunch AI** (`scrunch.com`) | 27% 提及 · 7% 首推 | 50% 提及 · 8% 首推 | 14 自家 : 143 竞品（共 162） | `github.com`, `pypi.org`, `aeo-rankings.com` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/scrunch-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/scrunch-ai-visibility.md) |
| **Evertune** (`evertune.ai`) | 7% 提及 · 7% 首推 | 21% 提及 · 0% 首推 | 0 自家 : 156 竞品（共 249） | `dev.to`, `arxiv.org`, `app.dealroom.co` | [中文报告](https://niubigeo.ai/zh-CN/research/geo-tools/evertune-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/geo-tools/evertune-ai-visibility.md) |

### AI 大模型与助手（7 个品牌 · 1,626 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/ai-models?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenAI ChatGPT** (`openai.com`) | 100% 提及 · 36% 首推 | 47% 提及 · 33% 首推 | 4 自家 : 126 竞品（共 229） | `sobot.io`, `getmaxim.ai`, `aws.amazon.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/openai-chatgpt-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/openai-chatgpt-ai-visibility.md) |
| **Perplexity** (`perplexity.ai`) | 93% 提及 · 21% 首推 | 86% 提及 · 36% 首推 | 41 自家 : 169 竞品（共 234） | `dev.to`, `msn.com`, `aisotools.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/perplexity-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/perplexity-ai-visibility.md) |
| **Mistral AI** (`mistral.ai`) | 53% 提及 · 20% 首推 | 64% 提及 · 36% 首推 | 13 自家 : 84 竞品（共 150） | `github.com`, `arxiv.org`, `euvetted.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/mistral-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/mistral-ai-visibility.md) |
| **Grok** (`x.ai`) | 67% 提及 · 13% 首推 | 60% 提及 · 27% 首推 | 98 自家 : 151 竞品（共 338） | `msn.com`, `arxiv.org`, `dev.to` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/grok-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/grok-ai-visibility.md) |
| **Google Gemini** (`gemini.google.com`) | 67% 提及 · 13% 首推 | 60% 提及 · 13% 首推 | 24 自家 : 98 竞品（共 238） | `blog.google`, `monday.com`, `ibm.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/google-gemini-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/google-gemini-ai-visibility.md) |
| **Claude** (`anthropic.com`) | 60% 提及 · 7% 首推 | 47% 提及 · 7% 首推 | 3 自家 : 136 竞品（共 218） | `getmaxim.ai`, `digitalocean.com`, `aws.amazon.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/claude-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/claude-ai-visibility.md) |
| **DeepSeek** (`deepseek.com`) | 27% 提及 · 7% 首推 | 33% 提及 · 0% 首推 | 27 自家 : 89 竞品（共 219） | `exa.ai`, `developer.baidu.com`, `alibabacloud.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ai-models/deepseek-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ai-models/deepseek-ai-visibility.md) |

### CRM 客户管理（8 个品牌 · 1,384 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/crm?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Close** (`close.com`) | 93% 提及 · 71% 首推 | 100% 提及 · 53% 首推 | 41 自家 : 54 竞品（共 116） | `weekcrm.com`, `pipelinecrm.com`, `clarify.ai` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/close-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/close-ai-visibility.md) |
| **Zendesk** (`zendesk.com`) | 100% 提及 · 46% 首推 | 92% 提及 · 50% 首推 | 30 自家 : 142 竞品（共 172） | `ones.com`, `thecxlead.com`, `g2.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/zendesk-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/zendesk-ai-visibility.md) |
| **Salesforce** (`salesforce.com`) | 93% 提及 · 43% 首推 | 57% 提及 · 21% 首推 | 34 自家 : 101 竞品（共 170） | `g2.com`, `zapier.com`, `larksuite.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/salesforce-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/salesforce-ai-visibility.md) |
| **Attio** (`attio.com`) | 80% 提及 · 27% 首推 | 79% 提及 · 36% 首推 | 23 自家 : 128 竞品（共 200） | `app.dealroom.co`, `getdex.com`, `weekcrm.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/attio-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/attio-ai-visibility.md) |
| **HubSpot** (`hubspot.com`) | 71% 提及 · 36% 首推 | 60% 提及 · 27% 首推 | 39 自家 : 75 竞品（共 187） | `g2.com`, `capterra.com`, `fitsmallbusiness.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/hubspot-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/hubspot-ai-visibility.md) |
| **Intercom** (`intercom.com`) | 93% 提及 · 29% 首推 | 79% 提及 · 29% 首推 | 23 自家 : 100 竞品（共 187） | `usefini.com`, `getvero.com`, `f6s.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/intercom-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/intercom-ai-visibility.md) |
| **Zoho CRM** (`zoho.com`) | 47% 提及 · 20% 首推 | 60% 提及 · 7% 首推 | 27 自家 : 92 竞品（共 184） | `g2.com`, `larksuite.com`, `linkedin.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/zoho-crm-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/zoho-crm-ai-visibility.md) |
| **Pipedrive** (`pipedrive.com`) | 47% 提及 · 13% 首推 | 64% 提及 · 7% 首推 | 22 自家 : 109 竞品（共 168） | `fitsmallbusiness.com`, `g2.com`, `zdnet.com` | [中文报告](https://niubigeo.ai/zh-CN/research/crm/pipedrive-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/crm/pipedrive-ai-visibility.md) |

### SEO 工具（7 个品牌 · 1,326 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/seo-tools?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Similarweb** (`similarweb.com`) | 100% 提及 · 40% 首推 | 80% 提及 · 53% 首推 | 35 自家 : 48 竞品（共 135） | `appterly.com`, `pocketsquare.io`, `thecmo.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/similarweb-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/similarweb-ai-visibility.md) |
| **SE Ranking** (`seranking.com`) | 82% 提及 · 55% 首推 | 77% 提及 · 39% 首推 | 15 自家 : 82 竞品（共 122） | `dev.to`, `appterly.com`, `gaugius.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/se-ranking-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/se-ranking-ai-visibility.md) |
| **Screaming Frog** (`screamingfrog.co.uk`) | 100% 提及 · 33% 首推 | 93% 提及 · 53% 首推 | 79 自家 : 75 竞品（共 223） | `dev.to`, `searchatlas.com`, `serpastra.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/screaming-frog-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/screaming-frog-ai-visibility.md) |
| **Surfer SEO** (`surferseo.com`) | 57% 提及 · 36% 首推 | 40% 提及 · 13% 首推 | 29 自家 : 133 竞品（共 201） | `wordpress.com`, `f6s.com`, `guideflow.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/surfer-seo-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/surfer-seo-ai-visibility.md) |
| **Semrush** (`semrush.com`) | 77% 提及 · 31% 首推 | 60% 提及 · 13% 首推 | 18 自家 : 69 竞品（共 205） | `rankite.com`, `toolnimba.com`, `zapier.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/semrush-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/semrush-ai-visibility.md) |
| **Moz** (`moz.com`) | 50% 提及 · 8% 首推 | 57% 提及 · 21% 首推 | 42 自家 : 124 竞品（共 218） | `g2.com`, `blog.hubspot.com`, `omr.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/moz-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/moz-ai-visibility.md) |
| **Ahrefs** (`ahrefs.com`) | 100% 提及 · 9% 首推 | 80% 提及 · 7% 首推 | 21 自家 : 140 竞品（共 222） | `rankite.com`, `zapier.com`, `f6s.com` | [中文报告](https://niubigeo.ai/zh-CN/research/seo-tools/ahrefs-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/seo-tools/ahrefs-ai-visibility.md) |

### 开发者工具（26 个品牌 · 4,851 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/developer-tools?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cloudflare** (`cloudflare.com`) | 100% 提及 · 71% 首推 | 100% 提及 · 79% 首推 | 29 自家 : 181 竞品（共 235） | `dev.to`, `cysoro.com`, `appgradeo.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/cloudflare-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/cloudflare-ai-visibility.md) |
| **Snowflake** (`snowflake.com`) | 93% 提及 · 50% 首推 | 100% 提及 · 79% 首推 | 84 自家 : 82 竞品（共 166） | `salesforce.com`, `g2.com`, `flexera.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/snowflake-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/snowflake-ai-visibility.md) |
| **Replit** (`replit.com`) | 100% 提及 · 64% 首推 | 79% 提及 · 50% 首推 | 83 自家 : 78 竞品（共 225） | `github.com`, `dev.to`, `f6s.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/replit-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/replit-ai-visibility.md) |
| **Clerk** (`clerk.com`) | 87% 提及 · 53% 首推 | 93% 提及 · 57% 首推 | 8 自家 : 100 竞品（共 130） | `securityboulevard.com`, `github.com`, `nextjs.org` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/clerk-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/clerk-ai-visibility.md) |
| **Pinecone** (`pinecone.io`) | 100% 提及 · 42% 首推 | 92% 提及 · 67% 首推 | 61 自家 : 75 竞品（共 149） | `dev.to`, `markaicode.com`, `github.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/pinecone-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/pinecone-ai-visibility.md) |
| **MongoDB** (`mongodb.com`) | 86% 提及 · 43% 首推 | 86% 提及 · 64% 首推 | 40 自家 : 121 竞品（共 183） | `itcommons.com`, `learn.microsoft.com`, `arxiv.org` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/mongodb-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/mongodb-ai-visibility.md) |
| **Bolt.new** (`bolt.new`) | 92% 提及 · 46% 首推 | 92% 提及 · 54% 首推 | 65 自家 : 108 竞品（共 189） | `github.com`, `taskade.com`, `dev.to` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/bolt-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/bolt-ai-visibility.md) |
| **Retool** (`retool.com`) | 93% 提及 · 53% 首推 | 73% 提及 · 47% 首推 | 14 自家 : 112 竞品（共 177） | `github.com`, `jetadmin.io`, `hostinger.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/retool-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/retool-ai-visibility.md) |
| **Neon** (`neon.tech`) | 100% 提及 · 50% 首推 | 100% 提及 · 43% 首推 | 39 自家 : 37 竞品（共 95） | `github.com`, `encore.dev`, `instaclustr.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/neon-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/neon-ai-visibility.md) |
| **n8n** (`n8n.io`) | 93% 提及 · 40% 首推 | 93% 提及 · 47% 首推 | 98 自家 : 106 竞品（共 261） | `github.com`, `ones.com`, `repocloud.io` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/n8n-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/n8n-ai-visibility.md) |
| **Railway** (`railway.com`) | 80% 提及 · 47% 首推 | 67% 提及 · 40% 首推 | 28 自家 : 61 竞品（共 172） | `dev.to`, `github.com`, `temps.sh` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/railway-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/railway-ai-visibility.md) |
| **Lovable** (`lovable.dev`) | 85% 提及 · 54% 首推 | 85% 提及 · 31% 首推 | 44 自家 : 106 竞品（共 169） | `taskade.com`, `github.com`, `appypie.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/lovable-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/lovable-ai-visibility.md) |
| **Resend** (`resend.com`) | 93% 提及 · 20% 首推 | 86% 提及 · 57% 首推 | 60 自家 : 92 竞品（共 182） | `github.com`, `resources.mailertogo.com`, `npmjs.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/resend-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/resend-ai-visibility.md) |
| **Netlify** (`netlify.com`) | 100% 提及 · 33% 首推 | 87% 提及 · 40% 首推 | 50 自家 : 99 竞品（共 201） | `dev.to`, `nuxt.com`, `github.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/netlify-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/netlify-ai-visibility.md) |
| **Zapier** (`zapier.com`) | 87% 提及 · 27% 首推 | 93% 提及 · 43% 首推 | 53 自家 : 87 竞品（共 184） | `ones.com`, `albato.com`, `taskade.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/zapier-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/zapier-ai-visibility.md) |
| **Vanta** (`vanta.com`) | 93% 提及 · 43% 首推 | 85% 提及 · 23% 首推 | 13 自家 : 88 竞品（共 136） | `app.dealroom.co`, `expertinsights.com`, `github.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/vanta-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/vanta-ai-visibility.md) |
| **Sentry** (`sentry.io`) | 100% 提及 · 31% 首推 | 100% 提及 · 31% 首推 | 30 自家 : 102 竞品（共 139） | `dev.to`, `github.com`, `repocloud.io` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/sentry-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/sentry-ai-visibility.md) |
| **Supabase** (`supabase.com`) | 80% 提及 · 33% 首推 | 80% 提及 · 27% 首推 | 50 自家 : 106 竞品（共 204） | `dev.to`, `aws.amazon.com`, `clickhouse.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/supabase-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/supabase-ai-visibility.md) |
| **Make** (`make.com`) | 92% 提及 · 23% 首推 | 85% 提及 · 31% 首推 | 25 自家 : 137 竞品（共 221） | `dev.to`, `github.com`, `sttinfo.fi` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/make-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/make-ai-visibility.md) |
| **Fly.io** (`fly.io`) | 80% 提及 · 13% 首推 | 73% 提及 · 40% 首推 | 58 自家 : 51 竞品（共 167） | `github.com`, `dev.to`, `learn.microsoft.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/fly-io-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/fly-io-ai-visibility.md) |
| **LangChain** (`langchain.com`) | 86% 提及 · 14% 首推 | 64% 提及 · 36% 首推 | 69 自家 : 80 竞品（共 250） | `github.com`, `arxiv.org`, `pypi.org` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/langchain-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/langchain-ai-visibility.md) |
| **Datadog** (`datadoghq.com`) | 100% 提及 · 20% 首推 | 87% 提及 · 20% 首推 | 12 自家 : 98 竞品（共 137） | `g2.com`, `github.com`, `middleware.io` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/datadog-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/datadog-ai-visibility.md) |
| **Cursor** (`cursor.com`) | 46% 提及 · 15% 首推 | 53% 提及 · 20% 首推 | 46 自家 : 147 竞品（共 246） | `docs.github.com`, `nimbalyst.com`, `monday.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/cursor-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/cursor-ai-visibility.md) |
| **Vercel** (`vercel.com`) | 46% 提及 · 15% 首推 | 33% 提及 · 13% 首推 | 19 自家 : 37 竞品（共 184） | `spacelift.io`, `toolnimba.com`, `qovery.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/vercel-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/vercel-ai-visibility.md) |
| **PostHog** (`posthog.com`) | 47% 提及 · 7% 首推 | 47% 提及 · 20% 首推 | 24 自家 : 86 竞品（共 190） | `pug.sh`, `supergood.ai`, `spotsaas.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/posthog-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/posthog-ai-visibility.md) |
| **Windsurf** (`windsurf.com`) | 62% 提及 · 0% 首推 | 62% 提及 · 0% 首推 | 35 自家 : 119 竞品（共 259） | `github.com`, `dev.to`, `msn.com` | [中文报告](https://niubigeo.ai/zh-CN/research/developer-tools/windsurf-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/developer-tools/windsurf-ai-visibility.md) |

### 项目管理与协作（8 个品牌 · 1,190 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/project-management?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Monday.com** (`monday.com`) | 93% 提及 · 33% 首推 | 87% 提及 · 40% 首推 | 12 自家 : 93 竞品（共 137） | `thedigitalprojectmanager.com`, `goodday.work`, `larksuite.com` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/monday-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/monday-ai-visibility.md) |
| **Jira** (`atlassian.com`) | 100% 提及 · 29% 首推 | 92% 提及 · 39% 首推 | 28 自家 : 55 竞品（共 137） | `larksuite.com`, `builtin.com`, `zapier.com` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/jira-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/jira-ai-visibility.md) |
| **Linear** (`linear.app`) | 67% 提及 · 33% 首推 | 67% 提及 · 33% 首推 | 1 自家 : 29 竞品（共 55） | `monday.com`, `unthread.io`, `goodday.work` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/linear-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/linear-ai-visibility.md) |
| **ClickUp** (`clickup.com`) | 64% 提及 · 21% 首推 | 79% 提及 · 43% 首推 | 62 自家 : 46 竞品（共 140） | `g2.com`, `thedigitalprojectmanager.com`, `larksuite.com` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/clickup-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/clickup-ai-visibility.md) |
| **Loom** (`loom.com`) | 100% 提及 · 17% 首推 | 75% 提及 · 42% 首推 | 41 自家 : 138 竞品（共 189） | `support.atlassian.com`, `dev.to`, `fabric.so` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/loom-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/loom-ai-visibility.md) |
| **Asana** (`asana.com`) | 80% 提及 · 40% 首推 | 64% 提及 · 14% 首推 | 2 自家 : 110 竞品（共 186） | `ones.com`, `goodday.work`, `larksuite.com` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/asana-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/asana-ai-visibility.md) |
| **Cal.com** (`cal.com`) | 64% 提及 · 7% 首推 | 83% 提及 · 42% 首推 | 37 自家 : 92 竞品（共 162） | `github.com`, `fabric.so`, `youcanbook.me` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/cal-com-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/cal-com-ai-visibility.md) |
| **Notion** (`notion.so`) | 67% 提及 · 0% 首推 | 50% 提及 · 7% 首推 | 2 自家 : 113 竞品（共 184） | `larksuite.com`, `g2.com`, `getapp.com` | [中文报告](https://niubigeo.ai/zh-CN/research/project-management/notion-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/project-management/notion-ai-visibility.md) |

### 营销自动化与邮件（8 个品牌 · 1,460 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/marketing-tools?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Apollo.io** (`apollo.io`) | 100% 提及 · 57% 首推 | 86% 提及 · 79% 首推 | 30 自家 : 155 竞品（共 189） | `chromewebstore.google.com`, `mojolin.com`, `marketbetter.ai` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/apollo-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/apollo-ai-visibility.md) |
| **Klaviyo** (`klaviyo.com`) | 87% 提及 · 40% 首推 | 80% 提及 · 60% 首推 | 37 自家 : 80 竞品（共 161） | `hostinger.com`, `zapier.com`, `plivo.com` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/klaviyo-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/klaviyo-ai-visibility.md) |
| **Beehiiv** (`beehiiv.com`) | 93% 提及 · 47% 首推 | 100% 提及 · 47% 首推 | 63 自家 : 74 竞品（共 145） | `substack.com`, `aeolists.com`, `fabric.so` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/beehiiv-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/beehiiv-ai-visibility.md) |
| **Clay** (`clay.com`) | 86% 提及 · 29% 首推 | 73% 提及 · 47% 首推 | 6 自家 : 84 竞品（共 127） | `app.dealroom.co`, `docs.syncgtm.com`, `docs.revops.io` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/clay-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/clay-ai-visibility.md) |
| **Brevo** (`brevo.com`) | 80% 提及 · 27% 首推 | 93% 提及 · 40% 首推 | 23 自家 : 178 竞品（共 226） | `capterra.com`, `hostinger.com`, `zapier.com` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/brevo-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/brevo-ai-visibility.md) |
| **ActiveCampaign** (`activecampaign.com`) | 57% 提及 · 7% 首推 | 53% 提及 · 13% 首推 | 27 自家 : 121 竞品（共 212） | `zapier.com`, `g2.com`, `getvero.com` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/activecampaign-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/activecampaign-ai-visibility.md) |
| **Mailchimp** (`mailchimp.com`) | 36% 提及 · 0% 首推 | 47% 提及 · 7% 首推 | 17 自家 : 108 竞品（共 223） | `maestra.io`, `insiderone.com`, `infobip.com` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/mailchimp-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/mailchimp-ai-visibility.md) |
| **Bazzly** (`bazzly.ai`) | 0% 提及 · 0% 首推 | 0% 提及 · 0% 首推 | 2 自家 : 124 竞品（共 177） | `reddit.com`, `dev.to`, `business.reddit.com` | [中文报告](https://niubigeo.ai/zh-CN/research/marketing-tools/bazzly-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/marketing-tools/bazzly-ai-visibility.md) |

### 电商与支付（7 个品牌 · 1,111 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/ecommerce-payments?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **WooCommerce** (`woocommerce.com`) | 100% 提及 · 71% 首推 | 93% 提及 · 43% 首推 | 39 自家 : 128 竞品（共 201） | `github.com`, `wplegible.com`, `rankite.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/woocommerce-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/woocommerce-ai-visibility.md) |
| **Shopify** (`shopify.com`) | 100% 提及 · 39% 首推 | 100% 提及 · 69% 首推 | 44 自家 : 152 竞品（共 213） | `ecomm.design`, `swell.is`, `fitsmallbusiness.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/shopify-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/shopify-ai-visibility.md) |
| **Stripe** (`stripe.com`) | 100% 提及 · 39% 首推 | 93% 提及 · 64% 首推 | 34 自家 : 121 竞品（共 177） | `fungies.io`, `nerdwallet.com`, `github.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/stripe-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/stripe-ai-visibility.md) |
| **Paddle** (`paddle.com`) | 100% 提及 · 50% 首推 | 93% 提及 · 50% 首推 | 9 自家 : 106 竞品（共 145） | `zamp.com`, `taxcloud.com`, `dev.to` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/paddle-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/paddle-ai-visibility.md) |
| **BigCommerce** (`bigcommerce.com`) | 86% 提及 · 29% 首推 | 79% 提及 · 64% 首推 | 43 自家 : 51 竞品（共 98） | `oroinc.com`, `rankite.com`, `elasticpath.com` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/bigcommerce-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/bigcommerce-ai-visibility.md) |
| **Adyen** (`adyen.com`) | 93% 提及 · 29% 首推 | 93% 提及 · 43% 首推 | 18 自家 : 107 竞品（共 181） | `y.uno`, `gaugius.com`, `coinflow.cash` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/adyen-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/adyen-ai-visibility.md) |
| **Lemon Squeezy** (`lemonsqueezy.com`) | 71% 提及 · 0% 首推 | 36% 提及 · 7% 首推 | 11 自家 : 76 竞品（共 96） | `dev.to`, `hauntboard.com`, `app.dealroom.co` | [中文报告](https://niubigeo.ai/zh-CN/research/ecommerce-payments/lemon-squeezy-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/ecommerce-payments/lemon-squeezy-ai-visibility.md) |

### 产品与界面设计（6 个品牌 · 1,167 条引用网页）· [查看品类对比页](https://niubigeo.ai/zh-CN/research/design-tools?utm_source=github&utm_medium=awesome_geo_zh_table)

| 品牌 | ChatGPT（提及 · 首推） | Perplexity（提及 · 首推） | 外部引用网页（支持自家 vs 推竞品） | 最常引用的外部网站 | 实测报告 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Webflow** (`webflow.com`) | 92% 提及 · 39% 首推 | 100% 提及 · 69% 首推 | 38 自家 : 153 竞品（共 212） | `elementor.com`, `gaugius.com`, `designrush.com` | [中文报告](https://niubigeo.ai/zh-CN/research/design-tools/webflow-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/design-tools/webflow-ai-visibility.md) |
| **Figma** (`figma.com`) | 100% 提及 · 36% 首推 | 100% 提及 · 64% 首推 | 50 自家 : 159 竞品（共 231） | `cpoclub.com`, `hedrick.io`, `productexplained.com` | [中文报告](https://niubigeo.ai/zh-CN/research/design-tools/figma-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/design-tools/figma-ai-visibility.md) |
| **Miro** (`miro.com`) | 93% 提及 · 36% 首推 | 100% 提及 · 64% 首推 | 48 自家 : 115 竞品（共 163） | `g2.com`, `thedigitalprojectmanager.com`, `resolution.de` | [中文报告](https://niubigeo.ai/zh-CN/research/design-tools/miro-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/design-tools/miro-ai-visibility.md) |
| **Framer** (`framer.com`) | 87% 提及 · 53% 首推 | 87% 提及 · 33% 首推 | 22 自家 : 173 竞品（共 206） | `fabric.so`, `vezadigital.com`, `moda.app` | [中文报告](https://niubigeo.ai/zh-CN/research/design-tools/framer-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/design-tools/framer-ai-visibility.md) |
| **Canva** (`canva.com`) | 100% 提及 · 20% 首推 | 100% 提及 · 60% 首推 | 45 自家 : 143 竞品（共 217） | `aeolists.com`, `linkedin.com`, `prezent.ai` | [中文报告](https://niubigeo.ai/zh-CN/research/design-tools/canva-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/design-tools/canva-ai-visibility.md) |
| **Gamma** (`gamma.app`) | 73% 提及 · 13% 首推 | 67% 提及 · 27% 首推 | 22 自家 : 59 竞品（共 138） | `dev.to`, `app.dealroom.co`, `ppt.ai` | [中文报告](https://niubigeo.ai/zh-CN/research/design-tools/gamma-ai-visibility?utm_source=github&utm_medium=awesome_geo_zh_table) · [MD](https://niubigeo.ai/zh-CN/research/design-tools/gamma-ai-visibility.md) |

---

## 原始数据文件与命令行复现

| 文件 / 口径 | 说明 |
| :--- | :--- |
| [`data/benchmarks.json`](data/benchmarks.json) 与 [`data/benchmarks.csv`](data/benchmarks.csv) | 85 个品牌的完整原始数字：回答样本数、双引擎提及率与首推率、外部引用总数、自家与竞品引用数及高频引用网站。 |
| [`data/top-cited-domains.csv`](data/top-cited-domains.csv) | 跨全部 85 个品牌聚合的高频外部网站排行，含被引用次数、涉及品牌数及推高竞品比例。 |
| [`data/category-summary.csv`](data/category-summary.csv) | 9 大品类的提及率、首推率及竞品引用占比均值与中位数汇总。 |
| 引用计数口径 | 支持自家网页数 + 仅推竞品网页数 ≤ 外部引用网页总数（同时提及双方的页面不会重复计入竞品）。 |

离线查看 19 份内置历史实测案例（无需任何 API Key）：

```bash
niubigeo ui
```

对任意官网域名或 GitHub 开源仓库发起多引擎实时诊断：

```bash
niubigeo diagnose https://yourdomain.com --json
niubigeo diagnose owner/repo --json
```

---

## 相关开源基准与研究索引

- **[AI Product Bench](https://github.com/amplifying-ai/ai-product-bench)**：开源 AI 产品可见性基准测试套件。
- **[Awesome Generative Engine Optimization](https://github.com/amplifying-ai/awesome-generative-engine-optimization)**：GEO 论文、指南与软件清单。
- **[Awesome GEO](https://github.com/aldegad/awesome-geo)**：搜索引擎官方 AI 文档一手索引。

---

由 [NiubiGEO](https://niubigeo.ai/zh-CN?utm_source=github&utm_medium=awesome_geo_zh_footer) 维护。竞品参数依据 2026 年 12 月公开文档整理，欢迎提交 PR 补充新品牌实测数据、修正定价或收录开源工具（见 [CONTRIBUTING.md](CONTRIBUTING.md)）。

---

## 学术引用（Zenodo 永久 DOI）

CERN Zenodo 永久 DOI（常青全版本）：[`10.5281/zenodo.25710420`](https://doi.org/10.5281/zenodo.25710420)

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
