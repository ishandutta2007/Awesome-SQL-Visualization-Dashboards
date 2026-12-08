# Awesome SQL Visualization & Dashboards

![Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-SQL-Visualization-Dashboards?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-SQL-Visualization-Dashboards?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-SQL-Visualization-Dashboards?style=flat-square&color=green" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **SQL Visualization & Business Intelligence** market is estimated at **$30–35B+** (2024) with a **12–15% CAGR** through 2030. The sector is **moderately concentrated** at the enterprise tier (Databricks, Salesforce/Tableau, Google/Looker, Microsoft/Power BI dominate ~60% of enterprise spend) but **highly fragmented** in the mid-market and modern BI-as-Code segments where 20+ vendors compete. The rise of **semantic layers**, **AI-assisted analytics**, and **embedded analytics** is driving consolidation, yet open-source innovation (Superset, Metabase, Evidence, Lightdash) keeps the long tail vibrant.

---

## 🏢 SaaS / Hosted Platforms

| # | Product | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / ARR) | Description |
|---|---------|------------------------|--------------------------|--------------------------------|-------------|
| 1 | **Databricks AI/BI Dashboards** | ~$0.40/DBU (Standard) → ~$2,000+/mo typical | 14-day free trial; Community Edition (local only, no managed hosting) | **$190B valuation** (Aug 2026) • $6.9B ARR (Jun 2026) | Cloud lakehouse visualization & SQL analytics suite featuring AI-assisted dashboard authoring, Genie conversational BI, and native Unity Catalog governance. |
| 2 | **Google Looker** | Custom (call sales); platform fee + $125–$250/user/mo | 30-day free trial; no perpetual free tier | **Part of Alphabet ($2T+)**; Looker acquired $2.6B (2019) | Enterprise BI & semantic modeling platform powered by LookML for governed SQL metrics, dashboards, and embedded analytics. |
| 3 | **Tableau Cloud** | **$15/user/mo** (Standard, billed annually) | **Tableau Desktop Free Edition** (local only, no cloud publishing); 14-day Tableau Cloud trial | **Part of Salesforce ($34B+ rev)**; Tableau acquired $15.7B (2019) | Industry-standard visual analytics & BI platform enabling drag-and-drop exploration, custom SQL connections, and enterprise dashboards. |
| 4 | **Sigma Computing** | ~$3,000–$5,000/mo (Team); custom Enterprise | 14-day free trial; no perpetual free tier | **$1.5B+ valuation** (2024, Series D $200M) | Cloud analytics & BI with spreadsheet-like interface backed by live SQL pushdown to cloud data warehouses. |
| 5 | **Mode (by ThoughtSpot)** | **$0** (Studio, up to 3 users) → Pro from ~$300/mo | **Studio: Free forever** (up to 3 users, core SQL/notebook features) | **Part of ThoughtSpot** ($4.2B valuation 2024); Mode acquired $200M (2023) | Collaborative analytics platform uniting fast SQL editor, integrated Python/R notebooks, and interactive HTML/JS visual dashboards. |
| 6 | **Hex** | **$0** (Community) → **$36/user/mo** (Professional, billed annually) | **Community: Free forever** (unlimited projects, up to 5 published apps, Medium compute) | **$500M+ valuation** (2023, Series B $52M) | Modern collaborative data workspace combining polyglot SQL & Python notebooks with interactive, publishable data apps & AI assistance. |
| 7 | **Lightdash Cloud** | **$3,000/mo** (Cloud Pro, unlimited users) | **Open Source: Free forever** (self-hosted); 14-day Cloud Pro trial | **$200M+ valuation** (2023, Series A $42M) | Managed BI-as-Code platform built natively for dbt projects, turning dbt models & metrics into governed self-service SQL dashboards. |
| 8 | **Evidence Cloud** | **$2,500/mo** (Team, unlimited users) | 30-day free trial; **Open Source: Free forever** (self-hosted) | **~$100M+ valuation** (2022, Seed $12M) | Hosted BI-as-Code publishing platform transforming SQL queries & Markdown into fast, version-controlled data apps & reports. |
| 9 | **Preset** | **$0** (Starter, up to 5 users) → **$20/user/mo** (Professional, billed annually) | **Starter: Free forever** (5 users, 1 workspace, unlimited dashboards/charts); 14-day Professional trial | **~$200M+ valuation** (2022, Series B $47M) | Fully managed cloud platform for Apache Superset offering multi-workspace governance, embedded analytics, automated upgrades, enterprise security. |
| 10 | **Metabase Cloud** | **$85/mo** (Starter, 5 users) → **$575/mo** (Pro, 10 users) | **Open Source: Free forever** (self-hosted); 14-day Cloud trial | **$200M+ valuation** (2021, Series B $30M) | Hosted BI platform combining visual no-code query builder with full SQL editor, interactive dashboards, alerts, and white-label embedding. |

> **Sorting:** By company valuation/ARR (descending). Pricing reflects 2024–2025 public data; always verify on vendor site.

---

## 📦 Open-Source GitHub Projects

| GitHub_Stars | Project | Description |
|-------|---------|-------------|
| [![Apache Superset Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers) | **[Apache Superset](https://github.com/apache/superset)** | Enterprise-ready data exploration & visualization platform featuring SQL Lab, 40+ chart types, caching, fine-grained RBAC, and embedded SDKs. |
| [![Metabase Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers) | **[Metabase](https://github.com/metabase/metabase)** | Popular BI tool allowing both non-technical users and SQL analysts to create interactive dashboards, automated Slack/email pulses, and SQL questions. |
| [![Grafana Stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers) | **[Grafana](https://github.com/grafana/grafana)** | Leading observability & operational dashboarding platform with rich SQL plugins for PostgreSQL, MySQL, ClickHouse, Trino, and DuckDB. |
| [![Redash Stars](https://img.shields.io/github/stars/getredash/redash?style=social&color=white)](https://github.com/getredash/redash/stargazers) | **[Redash](https://github.com/getredash/redash)** | Classic developer-loved SQL query editor & dashboarding tool supporting dozens of databases, scheduled refreshes, alerts, and API access. |
| [![Evidence Stars](https://img.shields.io/github/stars/evidence-dev/evidence?style=social&color=white)](https://github.com/evidence-dev/evidence/stargazers) | **[Evidence](https://github.com/evidence-dev/evidence)** | Code-driven BI framework allowing analysts to build fast, reactive data web apps & dashboards using only SQL and Markdown. |
| [![Lightdash Stars](https://img.shields.io/github/stars/lightdash/lightdash?style=social&color=white)](https://github.com/lightdash/lightdash/stargazers) | **[Lightdash](https://github.com/lightdash/lightdash)** | Open-source Looker alternative built for dbt that auto-generates a governed semantic layer & interactive SQL dashboards from dbt YAML files. |
| [![Cube Stars](https://img.shields.io/github/stars/cubejs/cube?style=social&color=white)](https://github.com/cubejs/cube/stargazers) | **[Cube](https://github.com/cubejs/cube)** | Universal semantic layer & metrics API sitting between cloud warehouses and visualization frontends to guarantee consistent SQL definitions. |
| [![Streamlit Stars](https://img.shields.io/github/stars/streamlit/streamlit?style=social&color=white)](https://github.com/streamlit/streamlit/stargazers) | **[Streamlit](https://github.com/streamlit/streamlit)** | Rapidly turn Python & SQL scripts into shareable interactive data apps & internal dashboards. |
| [![Apache Zeppelin Stars](https://img.shields.io/github/stars/apache/zeppelin?style=social&color=white)](https://github.com/apache/zeppelin/stargazers) | **[Apache Zeppelin](https://github.com/apache/zeppelin)** | Web-based notebook enabling interactive data ingestion, multi-engine SQL/Spark/Flink querying, and built-in dynamic chart visualization. |
| [![Marimo Stars](https://img.shields.io/github/stars/marimo-team/marimo?style=social&color=white)](https://github.com/marimo-team/marimo/stargazers) | **[Marimo](https://github.com/marimo-team/marimo)** | Next-gen reactive Python & SQL notebook that auto-executes dependent cells and deploys cleanly as interactive web apps. |
| [![Observable Framework Stars](https://img.shields.io/github/stars/observablehq/framework?style=social&color=white)](https://github.com/observablehq/framework/stargazers) | **[Observable Framework](https://github.com/observablehq/framework)** | Static site generator for data apps combining SQL/Python data loaders with reactive JS visualizations for fast dashboards. |
| [![Rill Data Stars](https://img.shields.io/github/stars/rilldata/rill?style=social&color=white)](https://github.com/rilldata/rill/stargazers) | **[Rill Data](https://github.com/rilldata/rill)** | Ultra-fast BI-as-Code tool powered by embedded DuckDB & ClickHouse for sub-second exploratory slice-and-dice operational dashboards. |
| [![DataEase Stars](https://img.shields.io/github/stars/dataease/dataease?style=social&color=white)](https://github.com/dataease/dataease/stargazers) | **[DataEase](https://github.com/dataease/dataease)** | Drag-and-drop BI & data visualization platform enabling rapid creation of interactive SQL dashboards and data screens. |
| [![Davinci Stars](https://img.shields.io/github/stars/edp963/davinci?style=social&color=white)](https://github.com/edp963/davinci/stargazers) | **[Davinci](https://github.com/edp963/davinci)** | Data Visualization Application Platform (DVAP) providing multi-source SQL querying, visual chart assembly, and role-based dashboard sharing. |
| [![NocoDB Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers) | **[NocoDB](https://github.com/nocodb/nocodb)** | Airtable alternative turning existing SQL databases into collaborative grid, gallery, Kanban, and chart views with granular permissions. |
| [![Hue Stars](https://img.shields.io/github/stars/cloudera/hue?style=social&color=white)](https://github.com/cloudera/hue/stargazers) | **[Hue (Hadoop User Experience)](https://github.com/cloudera/hue)** | Web-based SQL assistant & query editor providing autocomplete, result charting, and visual browsing across big data warehouses. |
| [![CloudBeaver Stars](https://img.shields.io/github/stars/cloudbeaver/cloudbeaver?style=social&color=white)](https://github.com/cloudbeaver/cloudbeaver/stargazers) | **[CloudBeaver](https://github.com/cloudbeaver/cloudbeaver)** | Lightweight web database manager & SQL editor (by DBeaver team) supporting data browsing, ER diagrams, and quick result visualizations. |
| [![JupyterLab Stars](https://img.shields.io/github/stars/jupyterlab/jupyterlab?style=social&color=white)](https://github.com/jupyterlab/jupyterlab/stargazers) | **[JupyterLab](https://github.com/jupyterlab/jupyterlab)** (with [JupySQL](https://github.com/jupysql/jupysql) & [Voila](https://github.com/voila-dashboards/voila)) | Foundational interactive computing environment widely paired with JupySQL & Plotly/Altair to turn SQL queries into shareable web dashboards. |
| [![Perspective Stars](https://img.shields.io/github/stars/finos/perspective?style=social&color=white)](https://github.com/finos/perspective/stargazers) | **[Perspective (FINOS)](https://github.com/finos/perspective)** | High-performance, WASM-powered interactive analytics & data viz component ideal for pivoting large SQL/Arrow datasets in the browser. |
| [![Apache ECharts Stars](https://img.shields.io/github/stars/apache/echarts?style=social&color=white)](https://github.com/apache/echarts/stargazers) | **[Apache ECharts](https://github.com/apache/echarts)** | Powerful JS visualization library underpinning Superset and custom SQL dashboard frontends with rich interactive charts. |
| [![BI-as-Code/Visivo Stars](https://img.shields.io/github/stars/visivo/visivo?style=social&color=white)](https://github.com/visivo/visivo/stargazers) | **[BI-as-Code / Visivo](https://github.com/visivo/visivo)** | Git-native BI framework enabling data teams to define SQL queries, Plotly charts, and dashboards declaratively in YAML. |
| [![Dash Stars](https://img.shields.io/github/stars/plotly/dash?style=social&color=white)](https://github.com/plotly/dash/stargazers) | **[Dash (Plotly)](https://github.com/plotly/dash)** | Build custom, production-grade analytical Python web applications & interactive SQL dashboards. |
| [![DbGate Stars](https://img.shields.io/github/stars/dbgate/dbgate?style=social&color=white)](https://github.com/dbgate/dbgate/stargazers) | **[DbGate](https://github.com/dbgate/dbgate)** | Cross-platform desktop & web SQL client featuring visual query designers, chart views, and schema exploration. |
| [![Shaper Stars](https://img.shields.io/github/stars/shaperhq/shaper?style=social&color=white)](https://github.com/shaperhq/shaper/stargazers) | **[Shaper](https://github.com/shaperhq/shaper)** | Minimalist, DuckDB-powered BI dashboarding tool built around pure SQL queries. |
| [![dbt Core Stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers) | **[dbt Core](https://github.com/dbt-labs/dbt-core)** | Model clean, tested, documented SQL tables & metrics that power downstream BI dashboards reliably. |

> **Sorting:** By GitHub_Stars (descending, as of Dec 2026). Stars_Badges link to each repo's stargazers page.

### 🎯 Recommended Open-Source Stack Combinations

| Use Case | Recommended Combination |
|----------|------------------------|
| **Full Self-Hosted BI Stack** | `dbt Core` + `Cube` (semantic layer) + `Apache Superset` or `Metabase` (dashboards) + `Evidence` or `Rill Data` (BI-as-Code) + `Marimo` (reactive data apps) |
| **Lightweight / Embedded** | `DuckDB` + `Evidence` / `Rill Data` / `Perspective` |
| **Data Notebooks → Dashboards** | `Marimo` / `JupyterLab + JupySQL + Voila` / `Hex` (SaaS) |
| **dbt-Native Semantic Layer** | `Lightdash` (OSS or Cloud) + `dbt Core` |
| **Real-Time / Operational** | `Grafana` + `ClickHouse` / `Apache Druid` / `Rill Data` |

---

## 🤝 How to Contribute

1. **Fork** the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- SQL visualization and BI platforms execute queries directly against production or analytical databases; deployments must enforce **read-only database roles**, **row-level security (RLS)**, **query timeouts**, and **SSO/RBAC access controls**.
- Self-hosted open-source BI tools require proper **caching layers**, **connection pooling**, **secret management**, and **regular metadata backups**.

---

## 💖 Support

Thank you for using **Awesome SQL Visualization & Dashboards**! If this list helped you discover a great tool, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** with your data team or on social media
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and maintained for the community!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-SQL-Visualization-Dashboards&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-SQL-Visualization-Dashboards&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-SQL-Visualization-Dashboards&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-SQL-Visualization-Dashboards&type=date&legend=top-left)

---

<p align="center">
  <strong>Made for data analysts, analytics engineers, data scientists, and BI developers. 🚀</strong>
</p>
