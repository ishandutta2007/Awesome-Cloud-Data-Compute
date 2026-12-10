# Awesome-Cloud-Data-Compute

![Awesome Cloud Data Compute Banner](assets/banner.svg)

## Top Cloud Data Compute Tools Ecosystem

<div align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-Data-Compute?style=flat-square&logo=github&color=gold" alt="Stars"/>
  <img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-Data-Compute?style=flat-square&logo=github&color=blue" alt="Forks"/>
  <img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-Data-Compute?style=flat-square&logo=github&color=green" alt="Issues"/>
  <img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-Data-Compute?style=flat-square&color=orange" alt="License"/>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>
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

> The global Cloud Data Warehouse and Data Lakehouse Compute market exceeds **$35 billion+** in 2026 and is projected to surpass **$85 billion by 2033** (**13.5%+ CAGR**), propelled by open-table interoperability (**Apache Iceberg** / **Delta Lake**) and AI/ML data pipelines. The market is **concentrated at the hyperscale enterprise layer**—anchored by **Google BigQuery**, **Amazon EMR**, **Databricks Compute**, and **Snowflake**—while remaining **moderately fragmented across specialized compute niches** such as real-time OLAP (**ClickHouse Cloud**), serverless Python/GPU clouds (**Modal**, **Anyscale**), and federated query engines (**Starburst Galaxy**).

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud Data Compute platforms, Serverless Query Engines, and Distributed Python/GPU Clouds. Platforms are **sorted by size (market cap/valuation/funding, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Compute & Table Format Support | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Google BigQuery](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Fully managed, serverless petabyte-scale data warehouse and AI lakehouse with BigQuery Omni, BI Engine, and BigFrames. | Standard SQL, Apache Iceberg (BigLake), Spark, Python, Vertex AI integration | **On-demand ($6.25/TiB scanned)** or **Capacity Editions** (from **$0.04/slot-hour**) | **Permanent Free Tier**: **1 TiB query processing/mo** + **10 GB active storage/mo** free forever (+$300 GCP trial) |
| **[Amazon EMR](https://amazon.com)** | **~$2T+ Parent Market Cap** (NASDAQ: AMZN) | 🟧 Managed cloud big-data compute platform running open-source Apache Spark, Hive, Trino, Presto, and Flink on EC2, EKS, or Serverless. | Apache Spark, Trino, Flink, Hive, Apache Iceberg, Delta Lake, Apache Hudi | **Pay-as-you-go** (EMR uplift from **~$0.011–$0.27/hr** on top of EC2/Spot; EMR Serverless per vCPU/GB-hr) | **No permanent free tier**; eligible for AWS Free Tier credits and Spot instance discounts up to 70%+ |
| **[Databricks Compute](https://databricks.com)** | **$190B Valuation** ($7B+ revenue run-rate; private decacorn) | 🧱 Unified Data Intelligence compute engine featuring vectorized **Photon** SQL Warehouses, Serverless Spark, and GPU clusters over Unity Catalog. | Apache Spark, Photon C++ engine, Delta Lake, Apache Iceberg, Ray on Spark, Python | **Consumption-based (DBUs)** (Starts at **$0.07–$0.22/DBU** + underlying AWS/Azure/GCP cloud compute) | **Permanent Free Edition / Trial**: Databricks Free Edition for learners + **14-day full enterprise free trial** |
| **[Snowflake](https://snowflake.com)** | **~$90B–$120B Public Market Cap** (NYSE: SNOW) | ❄️ Elastic multi-cluster MPP data warehouse and AI Data Cloud featuring Snowpark Python/Java compute, Dynamic Tables, and Iceberg tables. | ANSI SQL, Snowpark Python/Scala, Apache Iceberg, Cortex AI, Hybrid Tables | **Consumption-based** (Compute starts at **$2.00/credit** Standard; **$3.00/credit** Enterprise; Storage ~$23/TB/mo) | **No permanent free tier**; **30-day free trial** with **$400 in free compute/storage credits** |
| **[Starburst Galaxy](https://starburst.io)** | **$3.35B Valuation** ($414M+ raised, Series D unicorn; Trino creators) | 🌟 Fully managed **Trino** MPP query engine federating SQL queries across S3, Iceberg, Delta Lake, Snowflake, PostgreSQL, and MongoDB without ETL. | Trino SQL, Apache Iceberg, Delta Lake, Hive, 50+ federated connectors, Warp Speed caching | **Credit-based** (Starts at **$0.25/credit** on-demand; Enterprise custom-quoted) | **Permanent Free Tier**: Up to **$500 in free usage credits** / ongoing free developer tier for small clusters |
| **[ClickHouse Cloud](https://clickhouse.com)** | **$2B+ Valuation** ($300M+ raised, Series B/C unicorn) | ⚡ Serverless, real-time columnar OLAP database cloud delivering sub-second analytical queries over billions of rows with decoupled object storage. | ClickHouse SQL, Parquet/Iceberg/S3 table functions, Kafka/Postgres CDC, Vector Search | **Usage-based** (Basic tier from **~$50–$65/mo** metered per compute unit-hr & compressed storage) | **Permanent Free Tier / Trial**: **30-day free trial** with **$300 in cloud credits** (plus free developer tiers) |
| **[Modal](https://modal.com)** | **~$1B+ Valuation** ($110M+ raised, Series B unicorn) | 🚀 High-speed serverless Python and GPU cloud runtime spinning up thousands of containers in sub-seconds for AI inference, batch ETL, and Sandboxes. | Custom Python containers, NVIDIA H100/H200/B200/A100 GPUs, distributed queues & volumes | **Pay-per-second** (CPU from **~$0.000013/core-sec**; NVIDIA L4/A100/H100 billed per second of execution) | **Permanent Free Tier**: **$30/month in free compute credits** every month on Starter plan (up to 3 seats) |
| **[Anyscale](https://anyscale.com)** | **$1B+ Valuation** ($260M+ raised, Series C unicorn; Ray creators) | 🌐 Managed distributed AI and Python compute platform built on **Ray**, scaling data preprocessing, batch inference, and LLM fine-tuning across clouds. | Distributed Ray Core, Ray Data, Ray Train, Ray Serve, vLLM, AWS/GCP/Kubernetes | **Pay-as-you-go** (Compute uplift per vCPU/GPU-hr on top of AWS/GCP cloud instances; custom Enterprise) | **Free Trial**: **$100 in free trial credits** for hosted Anyscale workspaces and Ray clusters |

---

## 🛠️ Open-Source GitHub Projects

### Top Open-Source Repositories (Ranked by Stars)

- 🔥 **[Apache Spark](https://github.com/apache/spark)** <a href="https://github.com/apache/spark/stargazers"><img src="https://img.shields.io/github/stars/apache/spark?style=social&color=white" alt="Stars"/></a> — Unified analytics engine for large-scale batch and streaming data processing, SQL, and ML.
- ⚡ **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** <a href="https://github.com/ClickHouse/ClickHouse/stargazers"><img src="https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white" alt="Stars"/></a> — High-performance, column-oriented SQL database management system for real-time OLAP.
- 🤖 **[Ray](https://github.com/ray-project/ray)** <a href="https://github.com/ray-project/ray/stargazers"><img src="https://img.shields.io/github/stars/ray-project/ray?style=social&color=white" alt="Stars"/></a> — Unified framework for scaling AI and Python applications from a laptop to a cluster.
- 🐻‍❄️ **[Polars](https://github.com/pola-rs/polars)** <a href="https://github.com/pola-rs/polars/stargazers"><img src="https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white" alt="Stars"/></a> — Lightning-fast DataFrame library written in Rust with lazy execution and Apache Arrow support.
- 🦆 **[DuckDB](https://github.com/duckdb/duckdb)** <a href="https://github.com/duckdb/duckdb/stargazers"><img src="https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white" alt="Stars"/></a> — In-process SQL OLAP database management system for fast analytical queries on Parquet, CSV, and Iceberg.
- 🌊 **[Apache Flink](https://github.com/apache/flink)** <a href="https://github.com/apache/flink/stargazers"><img src="https://img.shields.io/github/stars/apache/flink?style=social&color=white" alt="Stars"/></a> — Stateful computations over unbounded and bounded data streams at scale.
- 🏛️ **[Presto](https://github.com/prestodb/presto)** <a href="https://github.com/prestodb/presto/stargazers"><img src="https://img.shields.io/github/stars/prestodb/presto?style=social&color=white" alt="Stars"/></a> — Distributed SQL query engine for running interactive analytic queries against data sources of all sizes.
- 🌸 **[Apache Doris](https://github.com/apache/doris)** <a href="https://github.com/apache/doris/stargazers"><img src="https://img.shields.io/github/stars/apache/doris?style=social&color=white" alt="Stars"/></a> — Easy-to-use, high-performance, real-time analytical database based on MPP architecture.
- 🐍 **[Dask](https://github.com/dask/dask)** <a href="https://github.com/dask/dask/stargazers"><img src="https://img.shields.io/github/stars/dask/dask?style=social&color=white" alt="Stars"/></a> — Flexible parallel computing library for analytics in Python, scaling NumPy, pandas, and scikit-learn.
- 🚀 **[Trino](https://github.com/trinodb/trino)** <a href="https://github.com/trinodb/trino/stargazers"><img src="https://img.shields.io/github/stars/trinodb/trino?style=social&color=white" alt="Stars"/></a> — Fast distributed SQL query engine for big data analytics across federated data sources.
- ⭐ **[StarRocks](https://github.com/StarRocks/starrocks)** <a href="https://github.com/StarRocks/starrocks/stargazers"><img src="https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white" alt="Stars"/></a> — Next-generation sub-second MPP OLAP database for real-time analytics and data lakehouse queries.
- ⚙️ **[Apache DataFusion](https://github.com/apache/datafusion)** <a href="https://github.com/apache/datafusion/stargazers"><img src="https://img.shields.io/github/stars/apache/datafusion?style=social&color=white" alt="Stars"/></a> — Extensible query execution framework written in Rust that uses Apache Arrow as its in-memory format.
- 🍷 **[Apache Pinot](https://github.com/apache/pinot)** <a href="https://github.com/apache/pinot/stargazers"><img src="https://img.shields.io/github/stars/apache/pinot?style=social&color=white" alt="Stars"/></a> — Realtime distributed OLAP datastore designed to answer OLAP queries with low latency.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-Data-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-Data-Compute&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Cloud Data Compute**! 🙏 If you find this repository helpful, please consider giving it a ⭐ **star**, **forking** it, or **sharing** it with the data engineering community.

If you'd like to support ongoing maintenance and curation, you can also ☕ [Buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)!

---

## 🤝 How to Contribute

We welcome contributions from everyone—regardless of background, identity, or experience level. Whether you are fixing a typo, adding a new cloud compute engine, or updating pricing and benchmark details, your help makes this resource better for the entire community.

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/add-engine`).
3. Commit your changes and open a Pull Request.

---

## ⚖️ Disclaimer

Pricing, valuations, and free-tier limits are subject to change by their respective providers. Always verify current details on the official vendor documentation.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Cloud-Data-Compute&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Cloud-Data-Compute_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Cloud-Data-Compute_growth.svg">
  </picture>
</a>
