# Writing Data to Files and Databases

Great Generator returns DataFrames so storage remains an explicit user decision.

## Pandas files

```python
df.to_csv("customers.csv", index=False)
df.to_json("customers.json", orient="records", lines=True, date_format="iso")
df.to_parquet("customers.parquet", index=False)
```

## Spark Parquet and Delta

```python
spark_df.write.mode("overwrite").parquet("/data/synthetic/customers")
spark_df.write.format("delta").mode("overwrite").save("/mnt/delta/customers")
```

## Databricks table

```python
spark_df.write.format("delta").mode("overwrite").saveAsTable(
    "dev.synthetic_customers"
)
```

## Microsoft Fabric Lakehouse

```python
spark_df.write.format("delta").mode("overwrite").save(
    "Tables/synthetic_customers"
)
```

## SQL databases with Pandas and SQLAlchemy

```python
import os
from sqlalchemy import create_engine

engine = create_engine(os.environ["DATABASE_SQLALCHEMY_URL"])
df.to_sql("synthetic_customers", engine, if_exists="replace", index=False)
```

The URL and installed driver determine whether the destination is Snowflake, Azure SQL, SQL Server, PostgreSQL, or another SQLAlchemy-supported database.

SQLite needs no external server:

```python
engine = create_engine("sqlite:///synthetic_data.db")
df.to_sql("synthetic_customers", engine, if_exists="replace", index=False)
```

## Cloud object storage

```python
df.to_parquet("s3://bucket/synthetic/customers.parquet")
df.to_parquet("gs://bucket/synthetic/customers.parquet")
df.to_parquet("abfss://container@account.dfs.core.windows.net/synthetic/customers.parquet")
```

Spark commonly uses `s3a://`, `gs://`, and `abfss://` paths configured by the runtime.

## Security and platform configuration

Install the required connector and configure authentication separately. Use managed identity, IAM roles, workload identity, environment variables, or a secret manager. Do not hardcode credentials. Great Generator does not configure cloud permissions, database drivers, catalogs, or external locations.
