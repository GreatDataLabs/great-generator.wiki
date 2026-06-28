# Quick Start with `generate_from_schema`

## Install

```bash
pip install great-generator
```

## Generate a Pandas DataFrame

```python
from great_generator import generate_from_schema

schema = {
    "customer_id": "string",
    "customer_name": "string",
    "email": "string",
    "age": "int",
    "balance": "double",
    "created_at": "timestamp",
    "account_status": "string",
}

df = generate_from_schema(schema, rows=1000)
print(df.head())
```

## Add business rules

```python
df = generate_from_schema(
    schema,
    rows=1000,
    custom_rules={
        "customer_id": {"prefix": "CUST"},
        "age": {"min": 18, "max": 85},
        "balance": {"min": 0, "max": 100000},
        "account_status": {"values": ["Active", "Inactive", "Pending"]},
    },
)
```

## Write it

```python
df.to_csv("customers.csv", index=False)
df.to_parquet("customers.parquet", index=False)
```

Next: [Supported Schema Input Types](Supported-Schema-Input-Types).
