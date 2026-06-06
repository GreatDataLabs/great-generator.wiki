# Great Generator: Enterprise Synthetic Data for Realistic Data Engineering Workloads

Great Generator is a developer-first Python library for creating realistic synthetic enterprise datasets. It helps engineers generate data that looks and behaves like a small enterprise system, with tables, keys, relationships, domain behavior, CDC-style events, anomalies, scale profiles, and export-ready outputs.

The goal is simple: give data teams useful synthetic data without waiting for production data access. Great Generator is useful for Spark and pandas workflows, ETL testing, lakehouse demos, BI prototypes, data quality validation, CDC pipeline testing, ML experiments, workshops, benchmarking, and research.

This is not just a fake-name or fake-email generator. Faker gives you fake values. Great Generator gives you believable data systems that can be used in real engineering workflows.

## The problem it solves

Modern data teams often need realistic data before they can safely use real data. That need shows up in demos, tests, architecture reviews, learning environments, notebooks, data quality tools, and performance benchmarks.

The problem is that enterprise data is rarely a single flat table. It has customers, orders, accounts, transactions, events, invoices, claims, shipments, devices, payments, and other entities that depend on each other. Tables need valid primary keys and foreign keys. Activity should vary over time. Some users should be more active than others. Some data should arrive late. Some records should be dirty when you are testing quality rules.

Using production data for these cases is often slow, sensitive, or unsafe. Manually creating realistic multi-table datasets is time-consuming. Great Generator exists to make that work practical.

Common problems it helps with:

- Creating demo data for data platforms, dashboards, and notebooks
- Testing Spark pipelines and lakehouse table layouts
- Validating CDC ingestion and incremental processing logic
- Building BI dashboards without production data
- Benchmarking partitioning, joins, and transformations
- Teaching SQL, pandas, Spark, dimensional modeling, and data engineering
- Testing nulls, duplicates, late-arriving records, outliers, skew, and broken foreign keys in a controlled way

## What makes Great Generator different

| Tool | Best at | How Great Generator is different |
| --- | --- | --- |
| Faker | Generating individual fake values such as names, emails, addresses, and phone numbers | Generates complete domain datasets with related tables, keys, event behavior, exports, CDC, and anomalies |
| SDV | Statistical synthetic modeling and learning distributions from existing datasets | Stays lightweight, template-driven, and developer-first for demos, tests, Spark jobs, and lakehouse workflows |
| Great Generator | Practical synthetic enterprise systems for developers and data engineers | Focuses on domain packs, relational consistency, pandas and Spark outputs, scale profiles, CDC simulation, controlled anomalies, and cloud-friendly exports |

Great Generator sits in the practical middle ground. It is not trying to model private production data. It is trying to help engineers quickly create credible synthetic systems that are useful for building, testing, teaching, and demonstrating data workflows.

## Key capabilities

### Domain-based generation

Great Generator can generate complete domain packs such as ecommerce, banking, healthcare, telecom, logistics, SaaS, insurance, manufacturing, and more. A domain pack returns a dictionary of tables rather than one isolated fake column.

That matters because most engineering work is relational. You need customers linked to orders, orders linked to order items, accounts linked to transactions, patients linked to encounters, and shipments linked to events.

### Relational consistency

By default, generated parent-child relationships are valid. Child tables reference keys that exist in parent tables. For example, `orders.customer_id` points to an existing customer and `order_items.order_id` points to an existing order.

This makes the generated data useful for joins, SQL modeling, pipeline tests, dbt-style checks, dimensional models, and relationship validation.

### Pandas and Spark support

Great Generator supports local pandas generation for notebooks, unit tests, demos, and small-to-medium datasets. It also supports optional Spark generation for larger datasets and cluster-based workflows.

Use pandas when you want fast local iteration. Use Spark when you want distributed DataFrames, lakehouse exports, partitioned files, or performance testing.

### CSV, JSON, Parquet, and Delta export

Generated tables can be written to common data formats:

- CSV for simple demos and teaching
- JSON for API-style or document-style examples
- Parquet for analytics and lakehouse workflows
- Delta for Delta Lake and Databricks-style workflows when Delta support is available

Exports use a table-per-folder layout so each generated table can be consumed independently.

### CDC simulation

The banking domain includes CDC-style customer changes. CDC output includes operations such as inserts, updates, and deletes, along with event timestamps, ingestion timestamps, sequence numbers, source systems, late-arriving flags, and duplicate flags.

This helps teams test incremental ingestion, ordering logic, merge behavior, and late-arrival handling.

### Anomaly injection

Great Generator can intentionally inject dirty data when requested. This is useful when testing data quality rules, pipeline resilience, alerting, and cleanup logic.

Supported anomaly types include nulls, duplicates, orphan foreign keys, late-arriving records, out-of-order events, outliers, skew, negative amounts, and invalid status codes.

### Schema-first sample generation

Domain packs are the main value, but Great Generator can also generate sample data from schemas you already have. It supports compact schema strings, pandas DataFrames, PySpark StructTypes, PySpark DataFrames, and internal schema objects.

This is useful when you need quick type-aware sample rows without building a full domain pack.

### Custom relational schema generation

When users already have multiple tables and relationships, `generate_relational(...)` creates referentially valid data from those table schemas. Users provide table names, row counts, primary keys, and foreign keys. Great Generator returns one DataFrame per table.

This matters because many teams need custom data shapes that are not covered by a prebuilt domain pack. It gives them the same parent-child consistency without forcing them to write a full generator.

### Scale profiles

Scale profiles let users start quickly without choosing every table count manually. Typical usage looks like `scale="tiny"`, `scale="small"`, `scale="medium"`, or `scale="large"`.

You can also override row counts by table when you need a specific shape for a test or benchmark.

### Cloud and lakehouse-friendly usage

For pandas, Great Generator writes to local filesystem paths. For Spark, it preserves the path you provide and lets the Spark runtime resolve it. That means Spark clusters can write to DBFS, Unity Catalog volumes, ADLS, S3, GCS, or other supported storage paths when the cluster is already configured.

The library does not create cloud credentials or configure storage connectors. It generates the data and hands Spark the path.

### Reproducible test and demo data

When repeatability matters, Great Generator supports deterministic generation through an optional seed parameter. The seed is not required for normal use, but it is useful for tests, examples, and research where the same input should produce the same output.

## Supported domain packs

| Domain | Typical tables | Useful scenarios |
| --- | --- | --- |
| `banking` | customers, accounts, transactions, cards, merchants, fraud_events, cdc_customer_changes | Fraud analytics, customer 360, transaction monitoring, CDC ingestion, data quality checks, lakehouse demos |
| `insurance` | customers, agents, policies, claims, premium_payments, risk_assessments, reinsurance_contracts | Claims processing, policy analytics, risk scoring demos, payments reconciliation, reinsurance examples |
| `telecom` | customers, plans, devices, subscriptions, usage_events, invoices, support_tickets | Usage analytics, churn analysis, billing demos, network-support scenarios, subscription reporting |
| `automotive` | customers, dealers, vehicles, sales, service_appointments, warranty_claims, telematics_events | Dealer analytics, service workflows, warranty analysis, connected-vehicle data, IoT-style demos |
| `healthcare` | patients, providers, facilities, encounters, claims, prescriptions, lab_results | Care analytics, claims demos, patient journey examples, EHR-style training data, reporting prototypes |
| `ecommerce` | customers, products, orders, order_items, payments, shipments, returns | Order analytics, marketplace demos, fulfillment workflows, returns analysis, BI dashboards |
| `energy` | customers, sites, meters, rate_plans, usage_readings, outages, bills | Smart-meter analytics, outage reporting, billing demos, utility usage forecasting examples |
| `manufacturing` | suppliers, plants, products, work_orders, production_runs, quality_inspections, inventory_movements | Quality analytics, factory throughput, supplier demos, IoT quality data, inventory workflows |
| `logistics` | shippers, warehouses, carriers, products, shipments, shipment_events, inventory_movements | Shipment tracking, warehouse analytics, ETA demos, carrier performance, supply-chain dashboards |
| `media` | users, content_titles, subscriptions, viewing_events, ad_campaigns, ad_impressions, game_sessions | Streaming analytics, ad reporting, content engagement, gaming telemetry, audience behavior demos |
| `public_sector` | residents, agencies, programs, applications, cases, payments, service_requests | Public services, benefits processing, case management, civic dashboards, education or tax examples |
| `hospitality` | customers, properties, rooms, reservations, stays, payments, reviews | Hotel analytics, booking demos, revenue reporting, guest experience, travel dashboards |
| `saas` | organizations, users, plans, subscriptions, features, usage_events, invoices, support_tickets | Product usage analytics, customer health, churn demos, billing examples, support operations |

## Quick start

Install the base package:

```bash
pip install great-generator
```

Install Spark support when you need Spark DataFrames:

```bash
pip install great-generator[spark]
```

Install Delta support when you need Delta exports outside a runtime that already provides it:

```bash
pip install great-generator[delta]
```

Install with a hyphen, import with an underscore:

```python
import great_generator
```

Generate ecommerce data:

```python
from great_generator import generate_domain

data = generate_domain("ecommerce", scale="small")

customers = data["customers"]
orders = data["orders"]
order_items = data["order_items"]
```

The returned value is a dictionary of tables. With the pandas engine, each table is a pandas DataFrame. With the Spark engine, each table is a Spark DataFrame.

For ecommerce, the dictionary includes tables such as:

```python
{
    "customers": customers_df,
    "products": products_df,
    "orders": orders_df,
    "order_items": order_items_df,
    "payments": payments_df,
    "shipments": shipments_df,
    "returns": returns_df,
}
```

## Practical examples

### A. Generate ecommerce data with pandas

Use this for notebooks, BI prototypes, local tests, and teaching examples.

```python
from great_generator import generate_domain

data = generate_domain("ecommerce", engine="pandas", scale="small")

customers = data["customers"]
orders = data["orders"]
products = data["products"]

print(customers.head())
print(orders.head())
```

### B. Generate banking data with CDC

Use this when testing incremental ingestion, merge logic, and CDC ordering.

```python
from great_generator import generate_cdc

cdc = generate_cdc(
    domain="banking",
    table="customers",
    rows=10_000,
    operations=["insert", "update", "delete"],
    late_arrival_rate=0.02,
    duplicate_rate=0.005,
)

print(cdc.head())
```

### C. Generate healthcare data for analytics demos

Use this for patient-journey analytics, claims examples, and healthcare reporting demos without using real patient data.

```python
from great_generator import generate_domain

healthcare = generate_domain("healthcare", scale="small")

patients = healthcare["patients"]
encounters = healthcare["encounters"]
claims = healthcare["claims"]

print(encounters.head())
```

### D. Generate anomaly-rich ecommerce data

Use this when testing data quality rules, alerting, cleanup logic, and pipeline failure handling.

```python
from great_generator import generate_domain

dirty = generate_domain(
    "ecommerce",
    scale="small",
    anomalies={
        "null_rate": 0.03,
        "duplicate_rate": 0.01,
        "late_arrival_rate": 0.02,
        "outlier_rate": 0.005,
        "invalid_status_rate": 0.01,
    },
)
```

### E. Generate Spark-scale banking data

Use this in Databricks, EMR, Synapse, Fabric-style Spark notebooks, Dataproc, or local PySpark environments.

```python
from great_generator import generate_domain

banking = generate_domain(
    "banking",
    engine="spark",
    scale="large",
    spark=spark,
)

transactions = banking["transactions"]
transactions.show(5)
```

### F. Export to Parquet

Use this for analytics workflows, table ingestion, and lakehouse demos.

```python
from great_generator import generate_domain

generate_domain(
    "banking",
    engine="spark",
    spark=spark,
    scale="large",
    output_path="s3a://demo-bucket/synthetic/banking",
    output_format="parquet",
    partition_by=["event_date"],
    writer_options={"compression": "snappy"},
    num_partitions=32,
)
```

### G. Export to Delta

Use this when your Spark runtime supports Delta, such as Databricks Runtime or a Spark session configured with Delta.

```python
from great_generator import generate_domain

generate_domain(
    "ecommerce",
    engine="spark",
    spark=spark,
    scale="large",
    output_path="dbfs:/Volumes/catalog/schema/volume/synthetic/ecommerce",
    output_format="delta",
    partition_by=["event_date"],
    writer_options={"overwriteSchema": "true"},
)
```

### H. Generate data from a custom schema

Use this when you already know the columns and need a quick sample DataFrame.

```python
from great_generator import generate_from_schema

sample = generate_from_schema(
    "customer_id int, customer_name string, amount double, active boolean, created_at timestamp",
    rows=1_000,
)

print(sample.head())
```

For Spark schemas, pass a PySpark StructType or an empty Spark DataFrame and provide or infer a SparkSession.


### I. Generate referential data from custom tables

Use this when you want your own multi-table schema instead of a prebuilt domain pack.

```python
from great_generator import generate_relational

data = generate_relational(
    tables={
        "customers": {
            "schema": "customer_id int primary key, name string, segment string",
            "rows": 100000,
        },
        "orders": {
            "schema": "order_id int primary key, customer_id int, order_date date, amount double",
            "rows": 1000000,
        },
        "payments": {
            "schema": "payment_id int primary key, order_id int, status string, paid_amount double",
            "rows": 1000000,
        },
    },
    relationships=[
        "orders.customer_id -> customers.customer_id",
        "payments.order_id -> orders.order_id",
    ],
)

customers = data["customers"]
orders = data["orders"]
payments = data["payments"]
```

The output is a dictionary of DataFrames. That means users can decide how and where to write the data.

For pandas:

```python
customers.to_csv("customers.csv", index=False)
orders.to_parquet("orders.parquet")
orders.to_json("orders.json", orient="records")
```

For Spark:

```python
data = generate_relational(
    tables={
        "customers": {
            "schema": "customer_id int primary key, name string",
            "rows": 100000,
        },
        "orders": {
            "schema": "order_id int primary key, customer_id int references customers.customer_id",
            "rows": 1000000,
        },
    },
    engine="spark",
)

customers = data["customers"]
orders = data["orders"]

customers.write.mode("overwrite").parquet("s3a://bucket/demo/customers")
orders.write.format("delta").mode("overwrite").save("dbfs:/Volumes/catalog/schema/volume/orders")
orders.write.mode("overwrite").saveAsTable("demo.orders")
```

In Spark notebooks, `engine="spark"` tries to use the active SparkSession. In scripts or local PySpark applications, users can pass `spark=your_spark_session` explicitly.

Generation and writing are separate by design. Great Generator creates the DataFrames, then users can write to CSV, JSON, Parquet, Delta, database tables, catalog tables, cloud storage, or any destination supported by their pandas or Spark runtime.

## Real-world use cases

Great Generator is useful when teams need credible data for engineering work without production data access.

Common adoption scenarios:

- ETL pipeline testing
- CDC ingestion testing
- Data quality rule validation
- Databricks lakehouse demos
- Microsoft Fabric or Azure Synapse demos
- Spark performance benchmarking
- BI dashboard prototyping
- ML model experimentation
- Conference workshops and tutorials
- Hackathon datasets
- Onboarding new data engineers
- Validating partitioning strategies
- Testing late-arriving records and duplicate handling
- Building training datasets for SQL, pandas, Spark, and data modeling exercises
- Demonstrating Bronze, Silver, and Gold layer transformations

## Architecture overview

```mermaid
flowchart LR
    A["Public API"] --> B["Domain Packs"]
    A --> O["Custom Relational Schemas"]
    B --> C["Relationship Graph"]
    O --> C
    B --> D["Distribution Helpers"]
    O --> D
    B --> E["Key Registry"]
    O --> E
    C --> F["Pandas Engine"]
    D --> F
    E --> F
    C --> G["Spark Engine"]
    D --> G
    E --> G
    F --> H["Anomaly Injector"]
    G --> H
    H --> I["Exporters"]
    I --> J["CSV"]
    I --> K["JSON"]
    I --> L["Parquet"]
    I --> M["Delta"]
    B --> N["CDC Generator"]
```

### Components in plain language

- **Public API**: The functions users call, such as `generate_domain`, `generate_from_schema`, `generate_cdc`, `list_domains`, and `export_data`.
- **Domain packs**: Prebuilt industry-oriented generators such as ecommerce, banking, healthcare, telecom, logistics, and SaaS.
- **Custom relational schemas**: User-provided tables, row counts, primary keys, and foreign keys for referential custom datasets.
- **Relationship graph**: The dependency map that ensures parent tables are generated before child tables.
- **Distribution helpers**: Utilities for weighted behavior, time patterns, skew, and realistic value ranges.
- **Key registry**: Tracks generated primary keys so child tables can reference valid parent keys.
- **Pandas engine**: Generates local pandas DataFrames for notebooks, tests, examples, and smaller datasets.
- **Spark engine**: Generates Spark DataFrames for cluster-scale workloads and lakehouse outputs.
- **Anomaly injector**: Adds controlled dirty data only when requested.
- **Exporters**: Write table-per-folder outputs in CSV, JSON, Parquet, and Delta formats.
- **CDC generator**: Produces change-event records for testing incremental pipelines.

## Example enterprise data flow

```mermaid
flowchart LR
    A["Great Generator"] --> B["Synthetic Domain Data"]
    B --> C["Local pandas or Spark Notebook"]
    C --> D["ADLS, S3, GCS, DBFS, or Unity Catalog Volume"]
    D --> E["Bronze Layer"]
    E --> F["Silver Transformations"]
    F --> G["Gold Analytics Tables"]
    G --> H["BI Dashboard"]
    G --> I["ML Experiment"]
    G --> J["Data Quality Tests"]
```

Great Generator helps teams rehearse real-world pipelines safely. A data engineer can generate synthetic domain data, write it to a lakehouse path, transform it through Bronze and Silver layers, and use the final tables for dashboards, ML experiments, or data quality checks.

## Anomaly injection

Synthetic data is most useful when it can be clean by default and dirty on purpose. Great Generator keeps relationships valid by default, then adds anomalies only when configured.

Supported anomalies include:

- Nulls
- Duplicates
- Orphan foreign keys
- Late-arriving records
- Out-of-order events
- Outliers
- Skew
- Negative amounts
- Invalid status codes

Example:

```python
from great_generator import generate_domain

data = generate_domain(
    "ecommerce",
    scale="small",
    anomalies={
        "null_rate": 0.02,
        "duplicate_rate": 0.01,
        "orphan_fk_rate": 0.001,
        "late_arrival_rate": 0.02,
        "outlier_rate": 0.005,
        "negative_amount_rate": 0.001,
        "invalid_status_rate": 0.01,
    },
)
```

This is valuable for testing whether pipelines catch bad records, quarantine problematic data, preserve auditability, and avoid silently producing incorrect analytics.

## CDC simulation

CDC simulation creates change records instead of only static table snapshots. This helps teams test incremental ingestion pipelines and merge logic.

CDC output includes:

- `operation`
- `before`
- `after`
- `event_timestamp`
- `ingestion_timestamp`
- `sequence_number`
- `source_system`
- `late_arriving`
- `duplicate`

Example:

```python
from great_generator import generate_cdc

cdc = generate_cdc(
    domain="banking",
    table="customers",
    rows=10_000,
    operations=["insert", "update", "delete"],
    late_arrival_rate=0.02,
    duplicate_rate=0.005,
)
```

Use this for testing ordering, deduplication, late-arrival handling, merge semantics, and downstream audit tables.

## Spark and lakehouse usage

Great Generator works well in Spark notebooks and cluster environments when the runtime is already configured for the target storage system.

Supported path styles depend on the Spark runtime:

| Environment | Example path | Notes |
| --- | --- | --- |
| Local pandas | `./synthetic/ecommerce` | Writes to local disk |
| Databricks | `dbfs:/Volumes/catalog/schema/volume/synthetic/ecommerce` | Prefer Unity Catalog volumes or external locations for new projects |
| AWS Spark | `s3a://bucket/prefix/synthetic/banking` | Requires S3A connector and IAM permissions |
| Azure Spark | `abfss://container@account.dfs.core.windows.net/synthetic/banking` | Requires ABFS connector and identity or ACL setup |
| GCP Spark | `gs://bucket/prefix/synthetic/ecommerce` | Requires GCS connector and service account permissions |

Practical notes:

- Spark writes depend on cluster filesystem connectors.
- Storage permissions must already be configured.
- Delta requires a Delta-supported runtime, such as Databricks Runtime or a Spark session configured for Delta.
- For Databricks, prefer Unity Catalog volumes or external locations over legacy DBFS root for new projects.
- Great Generator does not create cloud credentials, storage accounts, buckets, service principals, or Unity Catalog objects.

## When to use Great Generator

Use Great Generator when you need:

- Realistic multi-table synthetic data
- Fast demos
- Testable relationships
- Spark-scale generated datasets
- CDC simulation
- Dirty data for validation
- Repeatable testing when a seed is provided
- Export-ready data
- Learning or teaching datasets
- Lakehouse pipeline rehearsal
- BI or ML prototype data

## When not to use it

Great Generator is not:

- A privacy transformation tool
- A production data anonymization tool
- A heavyweight statistical synthetic data platform
- A database
- An orchestration system
- A credential manager
- A replacement for real production observability
- A guarantee that generated distributions match a specific real business

## Roadmap

The roadmap is practical and focused on making the library more useful for data engineers, platform teams, and educators.

Planned or likely additions:

- More domain packs such as education, real estate, cybersecurity, and agriculture
- JSON-native generation
- Richer schema-driven generation
- Schema introspection
- Richer streaming and Kafka-style simulation
- More export formats
- More anomaly controls
- Domain-pack authoring helpers
- Optional catalog registration helpers
- Cloud integration smoke tests
- More notebook examples for Databricks, Fabric, Synapse, EMR, and Dataproc

## Contribution guide

Contributions are welcome, especially where they make the generated data more useful in real engineering workflows.

Good contribution areas:

- New domain packs
- Better business behavior rules
- Spark performance improvements
- Documentation examples
- Cloud notebook examples
- Bug fixes
- Tests
- New anomaly patterns
- CDC scenarios
- Schema generation improvements

Before contributing, review these files in the repository:

- `CONTRIBUTING.md`
- `CODE_OF_CONDUCT.md`
- `SECURITY.md`
- `CHANGELOG.md`

## Suggested wiki sidebar

A useful GitHub Wiki structure for future pages:

- Home
- Getting Started
- Installation
- Quickstart
- Domain Packs
- Ecommerce Domain
- Banking Domain
- Healthcare Domain
- Spark and Delta Usage
- CDC Simulation
- Anomaly Injection
- Schema-Based Generation
- Cloud Deployment
- Architecture
- Use Cases
- Roadmap
- Contributing
- FAQ

## FAQ

### Is this a replacement for Faker?

No. Faker is great for individual fake values. Great Generator is for complete synthetic domain datasets with tables, relationships, behavior, exports, CDC, and anomalies.

### Is this a replacement for SDV?

No. SDV is useful for statistical synthetic modeling, especially when learning from existing datasets. Great Generator is a lightweight, developer-first tool for practical synthetic enterprise datasets.

### Does it use production data?

No. Great Generator creates synthetic data. It does not transform, anonymize, or learn from production data.

### Can it generate Spark DataFrames?

Yes. Install the Spark extra and call `generate_domain(..., engine="spark", spark=spark)`. In Python notebooks, the result is a PySpark DataFrame backed by Spark.

### Can it export Delta tables?

Yes, when Delta support is available in the runtime. Databricks Runtime usually includes Delta support. Other Spark environments may need Delta dependencies and configuration.

### Can I use it with Databricks?

Yes. Use the Spark engine in a Databricks notebook and write to supported paths such as Unity Catalog volumes, external locations, or other configured storage locations.

### Can I use it for Microsoft Fabric or Azure demos?

Yes, when the Spark environment can write to the target storage path. For Azure lakehouse workflows, paths such as `abfss://...` depend on the runtime, connector, and permissions.

### Can I control data size?

Yes. Use scale profiles such as `tiny`, `small`, `medium`, and `large`, or override row counts for specific tables.

### Can I inject bad data?

Yes. Pass an `anomalies` dictionary to generate controlled nulls, duplicates, orphan keys, late records, outliers, skew, negative amounts, and invalid statuses.

### Can I create referential data from my own tables?

Yes. Use `generate_relational(...)` with a `tables` dictionary and optional `relationships`. It returns a dictionary of DataFrames, so you can write each table with native pandas or Spark APIs.

### Can I create my own domain pack?

Yes. The project is designed around domain packs. New domain packs should define tables, relationships, realistic behavior, and tests.

## Closing

Great Generator helps engineers create synthetic systems, not just synthetic rows. It gives teams a safe way to build, test, teach, benchmark, and demo modern data platforms without waiting for production data access.
