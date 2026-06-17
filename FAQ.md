# FAQ

## Is Great Generator a data anonymization tool?

No. Great Generator creates synthetic data from templates. It does not anonymize or transform real production data.

## Is this just a wrapper around Faker?

No. Faker can generate individual values. Great Generator creates connected enterprise datasets with domain behavior, relationships, CDC, anomalies, and export support.

## Can I use this for Databricks demos?

Yes. Great Generator is designed to support Spark, Parquet, Delta, and lakehouse-style workflows.

## Can I use this for Microsoft Fabric demos?

Yes. You can generate CSV or Parquet data and use it in Fabric Lakehouse, OneLake, notebooks, or Power BI demos.

## Can I add a new industry domain?

Yes. Add a new domain pack with entities, relationships, realistic values, tests, and documentation.

## Does seed need to be provided?

No. Seed is optional. Use it when you want deterministic output for tests, tutorials, or research.

## Can I write to my own storage or database?

Yes. Great Generator returns pandas or Spark DataFrames, so you can write using native DataFrame APIs to CSV, JSON, Parquet, Delta, databases, or managed catalogs supported by your environment.
