# Awesome-Cloud-Data-Compute

# Top Cloud Data Compute Tools Ecosystem


<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub Forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Cloud Data Compute

> 🌟 A curated directory of leading Cloud Data Compute engines, serverless SQL & lakehouse warehouses, distributed Python/GPU compute clouds, and open-source query engines (`Apache Spark`, `ClickHouse`, `DuckDB`, `Trino`, `Ray`, `Apache Flink`, `Dask`) repositories.

---

## 📌 Overview

As enterprise data architectures decouple storage from compute over open table formats (**Apache Iceberg**, **Delta Lake**, **Apache Hudi**, **Apache Parquet**), modern **Cloud Data Compute** platforms provide elastic, serverless execution for batch ETL, sub-second OLAP analytics, distributed Python/AI workloads, and real-time stream processing.

This repository tracks the modern cloud data compute landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Managed serverless data warehouses, lakehouse query engines, distributed Python/Ray clusters, and cloud-native OLAP engines (e.g., Google BigQuery, Amazon EMR, Databricks Compute, Snowflake, ClickHouse Cloud, Modal, Anyscale, Starburst Galaxy, Dremio, Coiled).
- 🛠️ **Open-Source GitHub Projects**: Self-hosted distributed query & lakehouse engines (`Apache Spark`, `Trino`, `Presto`, `Apache Doris`, `StarRocks`, `Apache Pinot`), columnar OLAP databases (`ClickHouse`), in-process analytical engines (`DuckDB`, `Polars`, `DataFusion`), and distributed Python/AI compute frameworks (`Ray`, `Dask`, `Apache Flink`).

---

## 📑 Table of Contents

- [💡 Core Cloud Data Compute Concepts](#-core-cloud-data-compute-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud Data Compute Concepts

| Paradigm | Engine Architecture | Primary Focus |
|:---|:---|:---|
| **Serverless Lakehouse & MPP SQL** | Vectorized Execution (`Photon`, `Velox`, `DataFusion`) over Parquet/Iceberg | ⚡ Decoupled storage-and-compute SQL engines scaling elastically for petabyte-scale BI, ETL, and federated queries. |
| **Real-Time Columnar OLAP** | Compressed Columnar Storage + SIMD Vectorization (`ClickHouse`, `Doris`) | 📊 Sub-second analytical aggregations and high-concurrency user-facing dashboards over streaming and historical event tables. |
| **Distributed Python & AI Compute** | Task-Graph & Actor Schedulers (`Ray`, `Dask`, `Spark`) | 🤖 Scaling Python DataFrames, feature engineering, distributed batch inference, and GPU training across ephemeral cloud clusters. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud Data Warehouse and Data Lakehouse Compute market exceeds **$35 billion+** in 2026 and is projected to surpass **$85 billion by 2033** (**13.5%+ CAGR**), propelled by open-table interoperability (**Apache Iceberg** / **Delta Lake**) and AI/ML data pipelines. Hyperscale cloud engines (**Google BigQuery**, **Amazon EMR**, **Databricks Compute**, **Snowflake**) anchor enterprise data estates, specialized high-speed compute clouds (**ClickHouse Cloud**, **Modal**, **Anyscale**, **Starburst Galaxy**, **Dremio**, **Coiled**) dominate low-latency OLAP and Python/AI workloads, and open-source engines (**Apache Spark**, **ClickHouse**, **DuckDB**, **Trino**, **Ray**, **Apache Flink**) form the foundational runtime layer.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Data Compute platforms, Serverless Query Engines, and Distributed Python/GPU Clouds. Platforms are **sorted by size (market cap/valuation/funding, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Compute & Table Format Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Google BigQuery](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Fully managed, serverless petabyte-scale data warehouse and AI lakehouse with BigQuery Omni, BI Engine, and BigFrames. | Standard SQL, Apache Iceberg (BigLake), Spark, Python, Vertex AI integration | **On-demand ($6.25/TiB scanned)** or **Capacity Editions** (from **$0.04/slot-hour**) | **Permanent Free Tier**: **1 TiB query processing/mo** + **10 GB active storage/mo** free forever (+$300 GCP trial) |
| **[Amazon EMR](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Managed cloud big-data compute platform running open-source Apache Spark, Hive, Trino, Presto, and Flink on EC2, EKS, or Serverless. | Apache Spark, Trino, Flink, Hive, Apache Iceberg, Delta Lake, Apache Hudi | **Pay-as-you-go** (EMR uplift from **~$0.011–$0.27/hr** on top of EC2/Spot; EMR Serverless per vCPU/GB-hr) | **No permanent free tier**; eligible for AWS Free Tier credits and Spot instance discounts up to 70%+ |
| **[Databricks Compute](https://databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Unified Data Intelligence compute engine featuring vectorized **Photon** SQL Warehouses, Serverless Spark, and GPU clusters over Unity Catalog. | Apache Spark, Photon C++ engine, Delta Lake, Apache Iceberg, Ray on Spark, Python | **Consumption-based (DBUs)** (Starts at **$0.07–$0.22/DBU** + underlying AWS/Azure/GCP cloud compute) | **Permanent Free Edition / Trial**: Databricks Free Edition for learners + **14-day full enterprise free trial** |
| **[Snowflake](https://snowflake.com)** | **~$90B–$120B Public Market Cap** (NYSE: SNOW) | ❄️ Elastic multi-cluster MPP data warehouse and AI Data Cloud featuring Snowpark Python/Java compute, Dynamic Tables, and Iceberg tables. | ANSI SQL, Snowpark Python/Scala, Apache Iceberg, Cortex AI, Hybrid Tables | **Consumption-based** (Compute starts at **$2.00/credit** Standard; **$3.00/credit** Enterprise; Storage ~$23/TB/mo) | **No permanent free tier**; **30-day free trial** with **$400 in free compute/storage credits** |
| **[ClickHouse Cloud](https://clickhouse.com)** | **$2B+ Valuation** ($300M+ raised, Series B/C unicorn) | ⚡ Serverless, real-time columnar OLAP database cloud delivering sub-second analytical queries over billions of rows with decoupled object storage. | ClickHouse SQL, Parquet/Iceberg/S3 table functions, Kafka/Postgres CDC, Vector Search | **Usage-based** (Basic tier from **~$50–$65/mo** metered per compute unit-hr & compressed storage) | **Permanent Free Tier / Trial**: **30-day free trial** with **$300 in cloud credits** (plus free developer tiers) |
| **[Modal](https://modal.com)** | **~$1B+ Valuation** ($110M+ raised, Series B unicorn) | 🚀 High-speed serverless Python and GPU cloud runtime spinning up thousands of containers in sub-seconds for AI inference, batch ETL, and Sandboxes. | Custom Python containers, NVIDIA H100/H200/B200/A100 GPUs, distributed queues & volumes | **Pay-per-second** (CPU from **~$0.000013/core-sec**; NVIDIA L4/A100/H100 billed per second of execution) | **Permanent Free Tier**: **$30/month in free compute credits** every month on Starter plan (up to 3 seats) |
| **[Anyscale](https://anyscale.com)** | **$1B+ Valuation** ($260M+ raised, Series C unicorn; Ray creators) | 🌐 Managed distributed AI and Python compute platform built on **Ray**, scaling data preprocessing, batch inference, and LLM fine-tuning across clouds. | Distributed Ray Core, Ray Data, Ray Train, Ray Serve, vLLM, AWS/GCP/Kubernetes | **Pay-as-you-go** (Compute uplift per vCPU/GPU-hr on top of AWS/GCP cloud instances; custom Enterprise) | **No permanent free tier**; **Free trial credits** for hosted Anyscale workspaces and Ray clusters |
| **[Starburst Galaxy](https://starburst.io)** | **$3.35B Valuation** ($414M+ raised, Series D unicorn; Trino creators) | 🌟 Fully managed **Trino** MPP query engine federating SQL queries across S3, Iceberg, Delta Lake, Snowflake, PostgreSQL, and MongoDB without ETL. | Trino SQL, Apache Iceberg, Delta Lake, Hive, 50+ federated connectors, Warp Speed caching | **Credit-based** (Starts at **$0.25/credit** on-demand; Enterprise custom-quoted) | **Permanent Free Tier**: Up to **$500 in free usage credits** / ongoing free developer tier for small clusters |
