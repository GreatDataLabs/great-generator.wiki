# Great Generator Wiki

Great Generator is a developer-first Python library for generating realistic synthetic enterprise datasets for Pandas, Spark, lakehouse demos, testing, benchmarking, teaching, hackathons, dashboards, and research.

> Faker gives you fake values. Great Generator gives you a believable enterprise data system.

## What Great Generator does

Great Generator helps users create connected multi-table datasets with realistic values, primary-key/foreign-key relationships, domain behavior, CDC-style records, anomaly injection, labeled anomaly ground truth, SCD2 history, dimensional models, Data Vault models, scale profiles, recipes, CLI usage, and export support for CSV, JSON, Parquet, and Delta.

## Who this Wiki is for

This Wiki is useful for:

- data engineers building pipeline demos
- analytics engineers building dashboard datasets
- Spark and Databricks users testing lakehouse patterns
- teachers and workshop speakers
- hackathon teams
- researchers
- contributors who want to add new domains or features

## Start here

1. [Quickstart](Quickstart)
2. [Installation](Installation)
3. [Core Concepts](Core-Concepts)
4. [Realistic Value Generation](Realistic-Value-Generation)
5. [Supported Domains](Supported-Domains)
6. [Advanced Capabilities](Advanced-Capabilities)
7. [Dimensional and Data Vault Modeling](Dimensional-and-Data-Vault-Modeling)
8. [CLI and Dataset Recipes](CLI-and-Dataset-Recipes)
9. [Examples and Tutorials](Examples-and-Tutorials)

## Important note

Great Generator creates synthetic data from templates. It does not anonymize, de-identify, or transform real production data.

## Recommended navigation order

- New users: [Installation](Installation) -> [Quickstart](Quickstart) -> [Supported Domains](Supported-Domains)
- Data engineers: [Relationship-Aware Data Generation](Relationship-Aware-Data-Generation) -> [Spark Engine](Spark-Engine) -> [Export Formats](Export-Formats)
- Lakehouse users: [Databricks and Delta Lake Usage](Databricks-and-Delta-Lake-Usage) -> [Microsoft Fabric / OneLake Usage](Microsoft-Fabric-OneLake-Usage)
- Quality teams: [CDC Simulation](CDC-Simulation) -> [Anomaly Injection](Anomaly-Injection) -> [Advanced Capabilities](Advanced-Capabilities) -> [Testing and Reproducibility](Testing-and-Reproducibility)
- Contributors: [Adding a New Domain Pack](Adding-a-New-Domain-Pack) -> [Adding Realistic Reference Values](Adding-Realistic-Reference-Values) -> [Contributor Guide](Contributor-Guide)


## New in 0.1.1

- Labeled anomaly ground truth through `_anomaly_labels`.
- SCD2 history generation for temporal demos.
- CLI and dataset recipes.
- Dimensional model generation.
- Data Vault model generation.
- Advanced capability docs and RFC-backed roadmap items.
