<h1 align="center">Hi, I'm Luis Felipe 👋</h1>

<p align="center">
  <b>Data Analyst → Data Engineer</b><br>
  Building a cloud data warehouse from scratch for a Brazilian law firm, end to end and on my own.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/YOUR-LINKEDIN" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:YOUR-EMAIL" target="_blank">
    <img src="https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white" />
  </a>
  <img src="https://img.shields.io/badge/Based%20in-Brazil-009739?style=flat" />
  <img src="https://img.shields.io/badge/Open%20to-International%20roles-6f42c1?style=flat" />
</p>

---

### 🧠 About Me

I'm the data person at a multi-practice law firm in Brazil, where I handle the whole path from raw data in scattered tools to analytics-ready data for decision-makers: ingestion, modeling, data quality, privacy and dashboards.

I'm a **Data Analyst moving into Data Engineering**. The way I'm making that move is by building a real data platform for a real business, with real constraints: no budget, messy sources, sensitive personal data and no shared keys between systems.

---

### 🏗️ Featured Work: Legal Firm Data Platform

> A central data warehouse on **Google BigQuery** that brings together data from every department of the firm (marketing, client service, legal operations and finance).

**The problem**
- Data scattered across a CRM (Trello), a WhatsApp service platform, Meta Ads, social media and spreadsheets
- **No common key** across systems: clients can only be matched through personal data
- Highly sensitive data (legal and social security cases), so the design has to comply with **LGPD** (Brazil's GDPR) from day one
- Near-zero infrastructure budget

**What I'm building**
- 🥉🥈🥇 **Medallion architecture** (bronze → silver → gold) on BigQuery
- 🔗 **Entity resolution** to link the same client across systems without a shared ID
- 🔒 **Privacy by design**: handling and access control for personal data, reviewed with the firm's legal team
- 📊 Gold-layer models built to answer real business questions:
  - Which campaigns bring in leads that actually **sign contracts**?
  - How long does it take from **first contact to signed contract**?
  - How long does a benefit take to be granted, **by benefit type**?
  - How long until the firm collects the **full case value** (most clients pay in installments)?

🚧 *In progress. Because of client confidentiality the source code is private, but I'm publishing a version with synthetic data (see below).*

---

### 📂 Projects

| Project | Description | Stack |
|---|---|---|
| [**legal-data-platform-demo**](https://github.com/YOUR-USER/REPO) | Public version of the firm's warehouse using **synthetic data**: medallion layers, entity resolution and business marts | Python · SQL · BigQuery |
| [**meta-ads-pipeline**](https://github.com/YOUR-USER/REPO) | Pulls Meta Ads data and turns it into automated marketing reports | Python · Meta Marketing API |
| *coming soon* | | |

---

### 🛠️ Tech Stack

**Languages:** &nbsp;
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" />

**Cloud & Warehouse:** &nbsp;
<img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white" />
<img src="https://img.shields.io/badge/BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white" />

**Databases:** &nbsp;
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white" />

**Tools:** &nbsp;
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white" />

---

### 🚀 Currently Learning

- **Orchestration:** Airflow / Dagster
- **Transformations as code:** dbt
- **Data quality & testing:** data contracts, automated checks
- **Cloud data engineering:** working toward a GCP data engineering certification

---

### 🎯 What I'm Looking For

Data Engineering roles, **remote or international**, where I can build reliable pipelines and data platforms that people actually use to make decisions.

<p align="center"><i>Open to conversations: feel free to reach out on LinkedIn.</i></p>
