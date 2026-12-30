<h1 style="font-size: 3em; margin-bottom: 0;">Amruta Chandrakant Naik</h1>

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=1000&color=E69ACB&center=true&vCenter=true&width=480&lines=AI+Data+Engineer;Data+Engineer;Analytics+Engineer" alt="AI Data Engineer | Data Engineer | Analytics Engineer" />
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/amruta-naik-6a9091183">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://amrutanaik98.github.io/#/">
    <img src="https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Portfolio"/>
  </a>
  <a href="mailto:amrutanaik1198@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</div>

## About Me

- **AI Data Engineer** @ *Humanitarians AI* (Jul 2026 – Present)
- **3 years as a  Software Test Engineer** at *Amdocs* (client: AT&T)
- **M.S. in Information Systems** @ *Northeastern University*
- **[Microsoft Certified: Fabric Data Engineer Associate (DP-700)](https://learn.microsoft.com/en-us/users/amrutanaik-5977/credentials/certification/fabric-data-engineer-associate?tab=credentials-tab)**
- I build scalable data pipelines and cloud data platforms, and I'm working with LLMs, RAG systems, and vector databases.

---

## Experience

### AI Data Engineer — Humanitarians AI · Boston, MA · Jul 2026 – Present
- **Stack:** Python · Airflow · DuckDB · FastAPI · Pydantic · LangGraph · LangChain
- Built a Python runway-risk scoring pipeline (ingest → validate → score) that turns funding signals on private AI vendors into 5 sourced risk metrics, with every metric traced to its source and a human review gate before any verdict.
- Set up the data platform on Airflow, DuckDB and FastAPI: scheduled pipeline runs, persistent run history, and an API serving the processed data.
- Built a Pydantic validation workflow that turns unstructured sources into schema-checked, de-duplicated records.
- Extended the scorer into an agentic pipeline: a LangGraph research agent that gathers vendor funding signals, plus LangChain-based LLM extraction that feeds them into the validated scoring flow.

### Software Test Engineer  — Amdocs (client: AT&T) · Pune, India · Feb 2021 – Dec 2023
* Software Test Engineer (Jul 2022 – Dec 2023) · Functional Test Engineer (Feb 2021 – Jul 2022)*
- Built PySpark and SQL ETL pipelines ingesting network inventory data from 15+ multi-vendor systems, 50K+ records a day with full lineage tracking.
- Tuned 20+ Spark batch jobs (partition pruning, broadcast joins, caching), cutting runtimes by 45%.
- Built a Python/SQL data quality framework with 50+ validation rules, automating 80% of manual QA.
- Automated releases with Jenkins CI/CD and test gates across dev, QA and prod, cutting deployment failures by 40%.

---

## Featured Projects

### [Short-Video Watch-Time Prediction & Ranking System](https://github.com/Amrutanaik98/watchtime-ranking) — *in progress*
- **Stack (so far):** Python · DuckDB · pytest · GitHub Actions · Docker · Kafka (Redpanda) · Redis · MLflow
- **Planned:** PySpark · Delta Lake · dbt · Feast · LightGBM · PyTorch two-tower retrieval · FAISS · FastAPI · Airflow · Evidently · Grafana
- Building a TikTok-style feed ranker on **2.6M+ real interactions** from Kuaishou (KuaiRand): predicts how much of a video a user will watch, then ranks a personalized top 20.
- Week 1: data profiling found **exposure bias**. Recommended videos get a 0.32 average watch ratio vs **0.13** for randomly shown ones, so models are evaluated on the random-exposure set for a fair test.

### [Climate Intelligence Platform for Extreme Weather Prediction](https://github.com/Amrutanaik98/Climate-Intelligence-Platform-for-Extreme-Weather-Prediction)
- **Stack:** Python · Kafka · Spark Structured Streaming · Airflow · FastAPI · Streamlit · XGBoost · PyTorch · GCP · PostgreSQL
- Real-time weather ingestion from 80+ cities into a Kafka → Spark → medallion data lake → PostgreSQL star schema pipeline, with XGBoost/LSTM models predicting extreme weather events and an LLM layer for natural-language insights.

### [RAG Document Intelligence System](https://github.com/Amrutanaik98/RAG-Document-Intelligence-System)
- **Stack:** Python · FastAPI · Streamlit · LangChain · Sentence Transformers · HuggingFace LLMs · Pinecone · Databricks
- End-to-end retrieval-augmented generation system: document ingestion and chunking, vector embeddings into Pinecone, hybrid semantic/keyword search, and context-aware LLM responses served through a FastAPI backend and Streamlit UI.

### [Flight Data Analytics Pipeline](https://github.com/Amrutanaik98/Flight_Data_Analysis)
- **Stack:** Python · PySpark · Airflow · Terraform · AWS (S3, EC2, DynamoDB, Lambda, Glue) · Streamlit
- Airflow-orchestrated pipeline ingesting flight data via API, streaming through Lambda/SQS, batch-processing with Glue, and serving delay-prediction models (XGBoost, Random Forest) through a REST API and Streamlit dashboard.

### [Food Inspection – Dallas & Chicago](https://github.com/Amrutanaik98/Food_Inspection-Dallas_Chicago_BusinessIntelligence)
- **Stack:** Azure Data Factory · Databricks (PySpark) · Snowflake · Power BI · SQL
- End-to-end ELT pipeline with medallion architecture, transforming multi-city food inspection data in Databricks and Snowflake, surfaced through interactive Power BI dashboards with automated data-quality checks.

<details>
<summary>Other projects</summary>

- [IMDb Business Intelligence](https://github.com/Amrutanaik98/IMDb_Business_Intelligence) — Power BI + Snowflake BI dashboards
- [NYPD Crime Data Analysis](https://github.com/Amrutanaik98/NYPD_Data_Analysis) — large-scale crime data pipeline (ADF, Snowflake, Power BI)
- [Climate Impact on Global Crop Yields](https://github.com/Amrutanaik98/Climate_Impact_Analysis) — regression/time-series analysis in Python
- [Store Management System](https://github.com/Amrutanaik98/Store_Management_System) — Oracle SQL / PL/SQL OLTP database
- [NEU Grade Calculator](https://github.com/Amrutanaik98/NEUGradeCalculator) — JavaFX GPA calculator

</details>

---

## Core Stack

<div align="center">

| Category | Technologies |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-E25050?style=flat&logo=apache-spark&logoColor=white) |
| **Big Data & Streaming** | ![Spark](https://img.shields.io/badge/Spark-E25050?style=flat&logo=apache-spark&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-EB6E20?style=flat&logo=databricks&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apache-kafka&logoColor=white) |
| **Warehousing & Lakehouse** | ![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white) ![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat&logo=duckdb&logoColor=black) ![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-0078D4?style=flat&logo=microsoft&logoColor=white) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logo=amazon-dynamodb&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle%20SQL-F80000?style=flat&logo=oracle&logoColor=white) |
| **Cloud** | ![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazon-aws&logoColor=white) ![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white) ![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat&logo=google-cloud&logoColor=white) |
| **Orchestration & IaC** | ![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apache-airflow&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) |
| **CI/CD & Testing** | ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=github-actions&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white) |
| **ML & MLOps** | ![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white) |
| **BI & Apps** | ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=power-bi&logoColor=black) ![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white) |
| **APIs & Validation** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white) |
| **LLMs & AI** | ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat) ![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD700?style=flat&logo=huggingface&logoColor=black) ![RAG](https://img.shields.io/badge/RAG-FF6B6B?style=flat) ![AI Agents](https://img.shields.io/badge/AI%20Agents-6E40C9?style=flat) ![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat&logo=pinecone&logoColor=white) |

</div>
