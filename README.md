<div align="center">

<img src="assets/brand/banner.png" alt="ShadowTrace — APT Forecasting & Threat Intelligence Analytics" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R"/>
<img src="https://img.shields.io/badge/Shiny-1E1E2F?style=for-the-badge&logo=rstudioide&logoColor=75AADB" alt="Shiny"/>
<img src="https://img.shields.io/badge/Prophet%20%7C%20ETS-9370DB?style=for-the-badge&logo=meta&logoColor=white" alt="Prophet / ETS"/>
<img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
<img src="https://img.shields.io/badge/AlienVault%20OTX-111111?style=for-the-badge&logo=alienware&logoColor=white" alt="AlienVault OTX"/>

<img src="https://img.shields.io/badge/Unit-CSG3101%20Applied%20Project-6A4CE2?style=flat-square" alt="Applied Project"/>
<img src="https://img.shields.io/badge/Year-2025-6A4CE2?style=flat-square" alt="2025"/>
<img src="https://img.shields.io/badge/Status-Completed-00A888?style=flat-square" alt="Completed"/>
<img src="https://img.shields.io/badge/Source%20code-Private-E76624?style=flat-square&logo=github" alt="Source code private"/>

### Turning fragmented threat intelligence into **explainable, forward-looking** insight on Advanced Persistent Threat activity.

[Overview](#-overview) •
[Dashboard tour](#-dashboard-tour) •
[Architecture](#-system-architecture) •
[Data pipeline](#-data-pipeline) •
[Analytics engines](#-analytics-engines) •
[Engineering](#-engineering-highlights-docker-migration) •
[Quality](#-quality--testing) •
[Tech stack](#-tech-stack)

</div>

---

> [!NOTE]
> **This repository is a project showcase.** It documents the design, engineering and results of ShadowTrace, a university applied project.
> The source code, Docker image and datasets are **kept private** on purpose. Everything shown here comes from the project's documentation, diagrams and screenshots of the working application.

---

## 🛰️ Overview

Most threat-intelligence dashboards are **reactive**: they show indicators of compromise *after* a campaign has happened. **ShadowTrace** asks a different question: ***what is likely to happen next?***

ShadowTrace is a modular **R Shiny** analytics platform. It ingests monthly APT "pulses" from the **AlienVault Open Threat Exchange (OTX)**, cleans and normalises them in a reproducible ETL pipeline, and then:

- 📈 **forecasts** future APT activity with **Prophet**, falling back to **ETS** automatically when Prophet isn't suitable,
- 🎯 **scores and ranks adversary groups** with a transparent, explainable risk model,
- 🌍 **maps forecasted target countries** on an interactive choropleth,
- 🤖 **guides users** through an in-app HelpBot assistant (local FAQ first, LLM fallback),
- 📄 **exports filtered PDF intelligence reports** with one click,
- 🐳 runs anywhere as a **single, self-contained Docker image**.

<div align="center">

| 📊 Pulses analysed | 🕵️ Unique adversaries | 🧬 Indicators of compromise | 🗓️ Historical window | 🔮 Forecast horizon |
|:---:|:---:|:---:|:---:|:---:|
| **1,680** | **558** | **102,754** | **15 months**<br/><sub>Jun 2024 → Aug 2025</sub> | **3 – 18 months**<br/><sub>user-adjustable</sub> |

</div>

### 🎯 Project goals

| Goal | How ShadowTrace delivers it |
|---|---|
| **Accuracy** | Prophet time-series models with trend, seasonality and changepoint detection, plus a tiered ETS / persistence fallback |
| **Interactivity** | Reactive Shiny modules; Plotly, ECharts4R and Reactable visuals that update as you filter |
| **Explainability** | Forecast component breakdowns, confidence intervals and a factor-by-factor risk score, so nothing is a black box |
| **Scalability & modularity** | Independent modules connected through one reactive data bus, containerised with Docker |

---

## 🖥️ Dashboard tour

<div align="center">
<img src="assets/screenshots/overview.png" alt="ShadowTrace overview dashboard" width="95%"/>
<br/><sub><b>Overview:</b> headline KPIs, daily pulse counts and a global filter panel (month, date range, adversary, malware, attack ID, industry, country, IOC substring).</sub>
</div>

<br/>

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/screenshots/yearly-outlook.png" alt="Yearly outlook forecast"/>
<p align="center"><b>📈 Yearly Outlook</b><br/><sub>Historical monthly pulses with the Prophet fit, forecast, trend changepoints and prediction intervals.</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/screenshots/threat-map.png" alt="Forecasted threat map"/>
<p align="center"><b>🌍 Forecasted Threat Map</b><br/><sub>Choropleth of next month's top-N forecasted target countries, normalisable to a 0–100 intensity scale.</sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/screenshots/risk-assessment.png" alt="Adversary risk assessment"/>
<p align="center"><b>🎯 Adversary Risk Assessment</b><br/><sub>Top-5 high-risk adversaries, a deep-dive selector, a speedometer threat gauge and the score breakdown.</sub></p>
</td>
<td width="50%" valign="top">
<img src="assets/screenshots/helpbot.png" alt="ShadowTrace HelpBot" width="70%"/>
<p align="center"><b>🤖 HelpBot Assistant</b><br/><sub>Draggable, context-aware help panel with quick-question chips. It answers from a local FAQ first and only calls an LLM when needed.</sub></p>
</td>
</tr>
</table>

<details>
<summary><b>📸 More screenshots: category distributions, pulse table, forecast tables and controls</b></summary>

<br/>

**Category distributions:** top adversaries, tags and targeted countries for the selected window
<img src="assets/screenshots/category-distributions.png" alt="Category distributions"/>

**Pulse table:** the cleaned, searchable dataset with Copy / CSV / Excel export
<img src="assets/screenshots/pulse-table.png" alt="Pulse table"/>

**Next-month forecast overview:** an optimised, gated forecast (Prophet → ETS → Croston → weighted average) for adversaries and tags
<img src="assets/screenshots/next-month-forecast.png" alt="Next month forecast"/>

**Map scope selector:** zoom into Europe, Asia, Africa, North or South America
<img src="assets/screenshots/threat-map-scope.png" alt="Threat map scope"/>

<table>
<tr>
<td width="34%" valign="top"><img src="assets/screenshots/forecast-controls.png" alt="Forecast controls"/><p align="center"><sub>Forecast horizon, trend flexibility and prediction-interval controls</sub></p></td>
<td width="36%" valign="top"><img src="assets/screenshots/forecast-table.png" alt="Forecast data table"/><p align="center"><sub>Monthly forecast with lower / upper confidence bounds</sub></p></td>
<td width="30%" valign="top"><img src="assets/screenshots/filters-and-report.png" alt="Filters and PDF report"/><p align="center"><sub>Filters and one-click PDF report export</sub></p></td>
</tr>
</table>

</details>

---

## 🏗️ System architecture

ShadowTrace is a **modular Shiny micro-architecture**. Every feature is a self-contained module (UI and server function) orchestrated by a central controller. All modules share a single reactive master dataset, so a change in one place propagates automatically everywhere it matters. The architecture is documented following **ISO/IEC/IEEE 42010** and the **arc42** template, with **C4** diagrams.

```mermaid
flowchart LR
    U(["👤 Analyst / Responder / Manager<br/>Web browser"])

    subgraph DOCKER["🐳 Docker container · rocker/shiny · port 3838"]
        direction LR
        APP["🧭 Application Orchestrator<br/>navigation · theming · data loading"]
        BUS[("⚡ Reactive master dataset<br/>df_all()")]

        subgraph MODS["Analytical modules"]
            direction TB
            YO["📈 Yearly Outlook<br/>Prophet / ETS forecasting"]
            TM["🌍 Threat Map<br/>forecasted choropleth"]
            RA["🎯 Risk Assessment<br/>adversary scoring"]
            HB["🤖 HelpBot<br/>FAQ + LLM assistant"]
        end

        VIZ["🎨 Visual layer<br/>Plotly · ECharts4R · Reactable"]
        PDF["📄 PDF report<br/>TinyTeX"]
    end

    DATA[("🗄️ clean_data/<br/>cleaned .rds master dataset")]
    LLM{{"☁️ LLM API<br/>optional fallback"}}

    U <-->|HTTP / WebSocket| APP
    DATA --> BUS
    APP --> BUS
    BUS --> YO & RA
    YO -->|forecast output| TM
    YO & TM & RA --> VIZ
    VIZ --> U
    APP --> PDF
    HB -.->|only if no FAQ match| LLM
```

<details>
<summary><b>🗺️ Original C4 container and runtime-sequence diagrams</b></summary>
<br/>
<div align="center">
<img src="assets/diagrams/c4-container.png" alt="C4 Level 2 container diagram" width="80%"/>
<br/><sub>C4 Level 2: container diagram</sub>
<br/><br/>
<img src="assets/diagrams/runtime-sequence.png" alt="Runtime sequence diagram" width="70%"/>
<br/><sub>Runtime sequence: reactive dependencies mean only the affected modules recompute</sub>
</div>
</details>

### Reactive data propagation

A single user action ripples through the reactive graph. Only the components that depend on it are recomputed:

```mermaid
flowchart LR
    A["🔄 Reload data / filter change"] --> B[("df_all() updates")]
    B --> C["📈 Re-forecast"]
    C --> D["🌍 Map refreshes"]
    B --> E["🎯 Risk scores recompute"]
    C & D & E --> F["🖥️ UI auto-updates<br/>&lt; 1 s typical latency"]
```

| Layer | Responsibility |
|---|---|
| **Presentation** | Shiny modules and `shinydashboard` components, with a custom dark, purple-accented theme built to WCAG 2.1 AA contrast |
| **Application** | Reactive orchestration, forecasting, risk scoring, NLP help and report generation |
| **Data** | Cleaned `.rds` master dataset, loaded once and shared across modules through reactive caching |

---

## 🔄 Data pipeline

Raw OTX data is semi-structured JSON with nested lists, inconsistent naming and many missing fields. ShadowTrace runs a formal **Extract → Transform → Load** pipeline each month to turn it into a clean, ML-ready dataset.

```mermaid
flowchart LR
    OTX[("☁️ AlienVault<br/>OTX API")] --> E
    E["<b>① Extract</b><br/>authenticated fetch<br/>key via .Renviron<br/>50 results per page<br/>previous month only"] --> T
    T["<b>② Transform</b><br/>ID normalisation<br/>Year · Month · Day features<br/>metadata pruning<br/>nested-list flattening<br/>missing → UNKNOWN<br/>IOC extraction"] --> V
    V["<b>③ Validate</b><br/>date-window checks<br/>row-count anomalies<br/>null / placeholder sweep<br/>no residual lists"] --> L
    L[("<b>④ Load</b><br/>monthly .rds + .csv<br/>→ master dataset")] --> APP(["📊 ShadowTrace<br/>dashboard"])
```

<table>
<tr>
<td width="50%" valign="top">

**Key cleaning steps**

| # | Step | Why it matters |
|:-:|---|---|
| 1 | **ID normalisation** | Consistent identifiers across months |
| 2 | **Temporal features** | Gives the models explicit seasonality signals |
| 3 | **Metadata pruning** | Less noise, smaller data, lower privacy risk |
| 4 | **Text normalisation** | Merges name variants of the same group, e.g. *APT-28* / *Fancy Bear* → **APT28** |
| 5 | **List flattening** | Nested JSON becomes tabular strings |
| 6 | **UNKNOWN placeholders** | No `NA` values reach the models |
| 7 | **IOC consolidation** | One searchable indicator column |

</td>
<td width="50%" valign="top">

**Before → after (illustrative)**

*Raw OTX pulse*

| created | adversary | industries | author |
|---|---|---|---|
| 12-06-25 | `list(indicator="APT29")` | `list("Gov")` | analyst_x |
| 15-06-25 | `character(0)` | `NULL` | analyst_y |

*Cleaned record*

| Year | Month | Day | adversary | industries |
|---|---|---|---|---|
| 2025 | 6 | 12 | APT29 | Gov |
| 2025 | 6 | 15 | UNKNOWN | UNKNOWN |

**Storage strategy:** raw and cleaned data live in separate directories (data lineage), with dual **RDS** (fast, type-preserving) and **CSV** (portable) formats and a continuously appended master dataset.

</td>
</tr>
</table>

---

## 🧠 Analytics engines

### 📈 Forecasting engine with tiered fallback

Forecasting has to keep working even on short or noisy series. The engine chooses its model from the data it has and degrades gracefully instead of failing:

```mermaid
flowchart TD
    H[("Monthly aggregated history")] --> Q{"≥ 12 months<br/>of history?"}
    Q -->|Yes| P["🔮 Prophet<br/>trend + seasonality + changepoints"]
    Q -->|No| ETS["📉 ETS<br/>exponential smoothing"]
    P -->|fits| OUT["Forecast + confidence interval<br/>yhat · yhat_lower · yhat_upper"]
    P -.->|error caught by tryCatch| ETS
    ETS -->|fits| OUT
    ETS -.->|fails| PER["➡️ Persistence<br/>carry-forward baseline"]
    PER --> OUT
    OUT --> VIS["Plotly chart · Reactable table<br/>KPI cards: model used, latest month, YoY change"]
```

- **User-tunable:** forecast horizon (3–18 months), trend flexibility (changepoint prior scale), prediction intervals on or off
- **Explainable:** Prophet component plots break each forecast into its trend and seasonality
- **Fast:** results are cached and recomputed only when the inputs that drive them change

### 🎯 Adversary risk engine

Each adversary group receives a **0–10 risk score** built from three transparent factors. The dashboard shows every factor's contribution, so analysts can see exactly *why* a group ranks where it does.

<div align="center">
<img src="assets/charts/risk-score-model.png" alt="Risk score model: industry criticality 0-5, recent activity 0-2.5, sophistication 0-2.5" width="95%"/>
</div>

### 🌍 Threat-map pipeline

```mermaid
flowchart LR
    A["Forecast output<br/>country, estimated pulses"] --> B["Country name<br/>standardisation"]
    B --> C["Normalise intensity<br/>0 – 100"]
    C --> D["Top-N filter<br/>N = 5 – 50"]
    D --> E["Regional scope<br/>world · Europe · Asia · …"]
    E --> F["🗺️ Plotly choropleth<br/>with hover rank tooltips"]
```

### 🤖 HelpBot: privacy-first assistant

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Chat panel
    participant S as HelpBot server
    participant FAQ as Local FAQ store
    participant LLM as LLM API (optional)

    User->>UI: Ask a question
    UI->>S: process query
    S->>S: Scope guardrail: is it about ShadowTrace?
    alt Out of scope
        S-->>UI: Politely redirect to app features
    else In scope
        S->>FAQ: Keyword / token match
        alt FAQ match found
            FAQ-->>S: Local answer (no network call)
        else No match
            S->>LLM: Send the user's question only, never the dataset
            LLM-->>S: Generated answer
        end
        S-->>UI: Render answer
    end
    UI-->>User: Display response
```

---

## ⚙️ Engineering highlights: Docker migration

ShadowTrace was migrated from a fragile local RStudio setup to a **reproducible, cloud-ready Docker image** built on `rocker/shiny`. Containerisation was chosen over bare metal, VMs and Conda after a weighted decision matrix that compared isolation, reproducibility, portability, overhead and R/Shiny compatibility.

The migration exposed three serious problems. Each was traced to its root cause and fixed:

<div align="center">
<img src="assets/charts/docker-optimisation.png" alt="Docker migration before and after: build time 7h to 10-15 min, image size 6.8GB to 2.1GB, forecast runtime 20-25 min to 2-3 min, container startup success 40% to 100%" width="100%"/>
</div>

| 🐞 Problem | 🔍 Root cause | 🛠️ Fix | ✅ Outcome |
|---|---|---|---|
| **The "7-hour build"** | `texlive-full` (4 GB+) re-downloaded on every build for PDF reports | Replaced with **TinyTeX** (about 200 MB) | Build time **~7 h → 10–15 min**, image **6.8 → 2.1 GB**, build success **30% → 100%** |
| **"Dead on arrival" containers** | R packages (`plotly`, `echarts4r`, …) failed to install silently; Docker didn't stop | **Fail-fast validation gates** after each critical install | Startup success **40% → 100%**, debugging time **3–4 h → under 15 min** |
| **Frozen UI** | Every interaction re-ran the full Prophet and ETS pipeline | **Server-side reactive caching** and **gated forecast execution** | Forecast **20–25 min → 2–3 min**, CPU **98% → 60%** |

**Containerised vs. local performance:** the container didn't just match the local build, it beat it.

| Metric | Local RStudio | Docker | Result |
|---|:-:|:-:|:-:|
| Homepage load | 24.7 s | **19.3 s** | 🟢 21% faster |
| Filter response | 1.6 s | **1.4 s** | 🟢 faster |
| Peak CPU | 78% | **74%** | 🟢 lower |
| Forecast integrity | baseline | variance **< 0.1%** | 🟢 identical results |
| Cross-platform | — | Windows · Linux · macOS | 🟢 parity confirmed |

<details>
<summary><b>🧱 Image layer stack, root-cause analysis and context diagrams</b></summary>
<br/>
<div align="center">
<img src="assets/diagrams/docker-layers.png" alt="Docker image layer hierarchy" width="45%"/>
<img src="assets/diagrams/docker-context-c4-l1.png" alt="Docker migration context diagram" width="50%"/>
<br/><sub>Image layer hierarchy · C4 Level 1 migration context</sub>
<br/><br/>
<img src="assets/diagrams/root-cause-analysis.png" alt="Root cause analysis" width="95%"/>
<br/><sub>Root-cause analysis of the three migration issues</sub>
<br/><br/>
<img src="assets/diagrams/deployment-c4-l4.png" alt="Deployment environment diagram" width="70%"/>
<br/><sub>Deployment environment (C4 Level 4)</sub>
</div>
</details>

---

## 🔐 Security & privacy by design

| Principle | Implementation |
|---|---|
| **Local-first processing** | All analysis runs inside the Shiny process: no telemetry, no callbacks, and the app works fully offline or air-gapped |
| **Secret management** | API keys live in `.Renviron`, are never hard-coded, are excluded from version control and are checked before use |
| **Data minimisation** | The HelpBot sends only the user's typed question to an LLM, never dataset contents, and only when the local FAQ can't answer |
| **Session isolation** | Chat history exists only in session memory and is discarded when the session ends |
| **Container isolation** | Isolated runtime and filesystem scope, minimal exposed ports, non-root practices and image scanning (Trivy) |
| **Ethical OSINT** | Only publicly available threat intelligence is used; author metadata is stripped during cleaning |

---

## 🧪 Quality & testing

Testing followed a **V-model**, pairing each design level with a matching verification level: unit tests (`testthat`, `mockery`, `covr`), module integration tests (`testServer`, `shinytest2`), UI regression and browser tests (`shinytest2`, `RSelenium`), performance profiling (`profvis`, `shinyloadtest`) and security checks.

<table>
<tr>
<td width="48%" valign="top">
<img src="assets/diagrams/v-model-testing.png" alt="V-model testing framework"/>
</td>
<td width="52%" valign="top">

**Measured performance** (datasets of up to 50,000 pulses on an 8 GB machine)

| Metric | Result |
|---|:-:|
| Average UI response latency | **< 0.8 s** |
| Model recomputation | **1–2 s** |
| Prophet, 18-month horizon | **~1.5 s** |
| ETS fallback | **sub-second** |
| Filter + forecast + map on 50k rows | **< 3 s** |
| Memory per session | **< 500 MB** |

**Resilience:** `validate()` and `need()` guards, tiered forecast fallback, a FAQ-first chatbot and reactive fault isolation, so one failing module never takes down the others.

</td>
</tr>
</table>

---

## 🗂️ Development methodology

ShadowTrace was built with **Agile / Scrum** in 2–3 week sprints, with peer-reviewed merges, quality gates (linting, functional, performance and security checks), semantic version tagging and an **offline CI/CD pipeline**: commit → `renv::restore()` build → automated tests (≥ 95% pass gate) → containerise → deploy → verify.

```mermaid
flowchart LR
    P["🧭 Planning<br/>design & setup"] --> D["💻 Development<br/>module build"]
    D --> T["🧪 Testing<br/>unit · integration · UI"]
    T --> R["👀 Review<br/>peer + stakeholder"]
    R --> DE["🐳 Deployment<br/>containerise & release"]
    DE --> M["🔧 Maintenance<br/>versioning & updates"]
    M -. next sprint .-> P
```

<details>
<summary><b>📋 RACI matrix, toolchain and lifecycle diagrams</b></summary>
<br/>
<div align="center">
<img src="assets/diagrams/raci-matrix.png" alt="RACI matrix" width="60%"/>
<br/><br/>
<img src="assets/diagrams/toolchain.png" alt="Toolchain integration diagram" width="70%"/>
<br/><sub>Toolchain integration</sub>
<br/><br/>
<img src="assets/diagrams/dev-lifecycle.png" alt="Development lifecycle" width="35%"/>
</div>
</details>

---

## 🧰 Tech stack

| Area | Technologies |
|---|---|
| **Language & framework** | R · Shiny · shinydashboard · shinyWidgets · HTML / CSS / JavaScript |
| **Data engineering** | httr / httr2 · jsonlite · dplyr · lubridate · stringr · readr · countrycode |
| **Forecasting & ML** | prophet · forecast (ETS) · Croston · weighted-average ensembles |
| **Visualisation** | plotly (charts and choropleth) · echarts4r (gauges) · reactable (tables) |
| **Assistant** | Local FAQ matcher · LLM fallback via httr2 (OpenAI / Gemini) |
| **Reporting** | R Markdown → PDF via TinyTeX |
| **DevOps** | Docker · rocker/shiny · renv · Shiny Server · offline CI/CD scripts |
| **Testing** | testthat · mockery · covr · shinytest2 · RSelenium · profvis · shinyloadtest · Trivy |
| **Data source** | AlienVault OTX (OSINT), with MITRE ATT&CK technique IDs |

---

## 📚 Project documentation

The project produced a complete documentation suite alongside the application:

| Document | What it covers |
|---|---|
| 📐 **Design & Architecture Report** | ISO/IEC/IEEE 42010 / arc42 architecture, stakeholder analysis, requirement traceability, C4 diagrams, module design, security, performance, fault tolerance |
| 🧹 **Data Cleaning & Processing Methodology** | OTX retrieval, the eight-step cleaning pipeline, validation and QA, storage and versioning, ML implications |
| 🛠️ **Development Strategy** | Agile / Scrum process, RACI, toolchain, module build strategy, coding standards, V-model testing, CI/CD, risk management |
| ☁️ **Cloud Migration Report** | Docker migration strategy, decision matrix, build process, root-cause fixes, benchmarks, cloud-ready architecture |
| 📖 **User Guide** | A step-by-step walkthrough of every dashboard feature |
| ❓ **FAQ** | 34 questions covering scope, data, ML, security, deployment and roadmap |

*Nearly 300 pages of technical documentation and close to 40 architecture diagrams.*

---

## 💡 What this project demonstrates

<table>
<tr>
<td valign="top" width="33%">

**🔐 Cyber threat intelligence**
- APT tracking with OSINT data
- MITRE ATT&CK-aligned features
- Adversary risk modelling
- Strategic CTI reporting

</td>
<td valign="top" width="33%">

**📊 Data science & ML**
- End-to-end ETL in R
- Time-series forecasting (Prophet / ETS)
- Fallback & ensemble strategies
- Explainable analytics

</td>
<td valign="top" width="33%">

**🏗️ Software engineering**
- Modular reactive architecture
- Docker containerisation & optimisation
- Secure-by-design, privacy-first
- Formal architecture & testing standards

</td>
</tr>
</table>

---

## 🚀 Roadmap

```mermaid
timeline
    title ShadowTrace evolution
    Delivered : Single Docker container
              : Prophet / ETS forecasting
              : Risk engine, threat map, HelpBot
              : PDF reporting
    Next      : Multi-container setup (Docker Compose)
              : Automated CI/CD testing
              : Role-based access control
    Future    : Kubernetes orchestration
              : Cloud registry (ECR / Docker Hub)
              : Real-time streaming ingestion
              : ML anomaly detection (Isolation Forest, LSTM)
              : SIEM integration (Splunk / Elastic)
```

---

<div align="center">

<img src="assets/brand/logo.png" alt="ShadowTrace logo" width="180"/>

**ShadowTrace** · Applied Project (CSG3101) · 2025

<sub>🔒 The source code is private. This repository exists to showcase the project's design, engineering and outcomes.<br/>If you'd like to discuss the project or see a walkthrough, feel free to reach out through my GitHub profile.</sub>

</div>
