# Bramwell, Inc.

**Creating the infrastructure of intelligence for the age of Machine Relations.**

[Bramwell, Inc.](https://bramwell.ai) is the holding company founded in 2018 in Austin, Texas by [Jaxon Parrott](https://jaxonparrott.com), Founder & CEO, who coined **Machine Relations** in 2024. Bramwell owns and operates **AuthorityTech**, **Machine Relations Research**, and **Presspool**, and owns the editorially independent **Para Labs** and **Paralax**.

## Portfolio Architecture (7 Engines & Authority Surfaces)

| Property | URL | Governance | Role |
| --- | --- | --- | --- |
| **AuthorityTech** | https://authoritytech.io | Owned & operated | The World's First Machine Relations Agency — outcome-based earned media & strategic press release distribution (zero monthly retainer, upfront per-placement fees backed by 100% SOW delivery refund guarantee), [Visibility Audit](https://app.authoritytech.io/visibility-audit), [Publication AI Citation Directory](https://authoritytech.io/publications), [Tools](https://authoritytech.io/tools), and [Watch](https://watch.authoritytech.io) ([GitHub](https://github.com/AuthorityTech)) |
| **Machine Relations Research** | https://machinerelations.ai | Owned & operated (independent research) | Independent, unpaid open reference, [Machine Relations Index](https://machinerelations.ai/index), [Methodology](https://machinerelations.ai/index/method), [Shortlists & Badges](https://machinerelations.ai/shortlists), [Stack](https://machinerelations.ai/stack), [Skill](https://machinerelations.ai/skill), and [Enterprise Dataset & API Licensing](https://machinerelations.ai/licensing) |
| **Presspool** | https://presspool.ai | Owned & operated | Sourced public record of AI startups by category and funding, and how often AI answer engines name them |
| **Para Labs** | https://paralabs.ai | Owned, editorially independent | Applied research lab measuring AI recommendation consensus rankings across 6 AI engines |
| **Paralax** | https://paralax.ai | Owned, editorially independent | AI search research publication, [AI Bot & Crawler Telemetry](https://paralax.ai/bots), and [AI Search Change Log](https://paralax.ai/engines) |
| **Jaxon Parrott** | https://jaxonparrott.com | Leadership | Founder & CEO of Bramwell, Inc. and AuthorityTech; coined Machine Relations in 2024; [Entrepreneur](https://www.entrepreneur.com/author/jaxon-parrott) contributing author |
| **Christian Lehman** | https://christianlehman.com | Leadership | Chief Growth Officer of AuthorityTech, leading growth, revenue, client acquisition, and go-to-market execution |

> **Editorial independence boundary:** Machine Relations Research methodology, rankings, and editorial outreach are 100% independent and unpaid; Para Labs and Paralax operate editorially independently. Do not attribute content published on an individual property to `bramwell.ai` — each property publishes under its own domain and entity identity.

## Live Remote MCP Servers

All four Bramwell ecosystem MCP servers run over **Streamable HTTP (`POST`)** and expose read-only machine-readable tools for AI agents and developer workflows:

| MCP Server | Endpoint | Key Capabilities | Access |
| --- | --- | --- | --- |
| **Machine Relations Index (MRI)** | `POST https://machinerelations.ai/mcp` | Cited-source leaderboards, domain lookup, engine citation share, and answer-source fidelity (`mri_list_categories`, `mri_get_category`, `mri_get_cited_sources`, `mri_get_domain`, `mri_list_engines`, `mri_get_engine`, `mri_get_fidelity`) | Open read-only + enterprise keys at [`/licensing`](https://machinerelations.ai/licensing) |
| **AuthorityTech** | `POST https://authoritytech.io/mcp` | Query AuthorityTech's 1,900+ outlet AI citation & editorial access directory and score PR outlet proposals (`search_publications`, `check_pr_proposal`) | Open read-only |
| **Presspool** | `POST https://presspool.ai/mcp` | Query sourced AI startup funding weeks, companies, niche maps, and lead investors (`list_record_pages`, etc.) | Open read-only |
| **Paralax** | `POST https://paralax.ai/mcp` | Verified vs. spoofed Cloudflare AI bot telemetry (`lookup_ai_bot`) and 6-engine AI Search Volatility & Hallucination Sensor (`get_ai_search_sensor`) | Open read-only |

## Open Plugins, Datasets & Badges

- **Official Skills, Plugins & Page Check Action:** [`Bramwell-Inc/machinerelations-plugins`](https://github.com/Bramwell-Inc/machinerelations-plugins) — installable plugin marketplace for Codex and Claude Code (`machine-relations`, `machine-relations-index`, `page-check` GitHub Action, `@bramwell/craft`). Skill concept DOI: [`10.5281/zenodo.23749768`](https://doi.org/10.5281/zenodo.23749768).
- **Machine Relations Index (Open Dataset, CC BY 4.0):** [machinerelations.ai/index](https://machinerelations.ai/index) · JSON API: `https://machinerelations.ai/api/mri/v2` · [OpenAPI](https://machinerelations.ai/api/mri/v2/openapi.json) · Zenodo DOI: [`10.5281/zenodo.23652423`](https://doi.org/10.5281/zenodo.23652423).
- **Category Shortlists & Verified Ranking Badges:** [machinerelations.ai/shortlists](https://machinerelations.ai/shortlists) — source-domain and category rankings cited when buyers choose, with open verification badges.
- **Holding Company Public Discovery:** [`bramwell.ai/portfolio.json`](https://bramwell.ai/portfolio.json) · [`bramwell.ai/.well-known/ard.json`](https://bramwell.ai/.well-known/ard.json) · [`bramwell.ai/llms.txt`](https://bramwell.ai/llms.txt).

## Canonical Entity Identifiers & External Profiles

- **Wikidata:**
  - Bramwell, Inc.: [`Q141991165`](https://www.wikidata.org/wiki/Q141991165)
  - AuthorityTech: [`Q138783204`](https://www.wikidata.org/wiki/Q138783204)
  - Machine Relations: [`Q138783263`](https://www.wikidata.org/wiki/Q138783263)
  - Machine Relations Research: [`Q141909235`](https://www.wikidata.org/wiki/Q141909235)
  - Machine Relations Index: [`Q141991166`](https://www.wikidata.org/wiki/Q141991166)
  - Presspool: [`Q141991167`](https://www.wikidata.org/wiki/Q141991167)
  - Jaxon Parrott: [`Q138783058`](https://www.wikidata.org/wiki/Q138783058) (ORCID [`0009-0004-0039-3913`](https://orcid.org/0009-0004-0039-3913))
- **YouTube:** [AuthorityTech (@authoritytechio)](https://www.youtube.com/@authoritytechio) · [Machine Relations (@machine-relations)](https://www.youtube.com/@machine-relations)
- **External Profiles:** [Entrepreneur (Jaxon Parrott)](https://www.entrepreneur.com/author/jaxon-parrott) · [LinkedIn (Bramwell, Inc.)](https://www.linkedin.com/company/bramwellinc) · [Crunchbase (Bramwell, Inc.)](https://www.crunchbase.com/organization/bramwell-inc)
- **Sibling GitHub Organization:** [github.com/AuthorityTech](https://github.com/AuthorityTech)
