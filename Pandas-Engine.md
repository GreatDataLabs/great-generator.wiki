# Pandas Engine

Use the pandas engine for local development, notebooks, unit tests, demos, CSV/JSON/Parquet export, and small-to-medium datasets.

```python
from great_generator import generate_domain

data = generate_domain("ecommerce", engine="pandas", scale="small", realism="realistic")
orders = data["orders"]
```

Pandas output is a dictionary of pandas DataFrames.

```python
for table_name, df in data.items():
    print(table_name, len(df))
```

Write with pandas when you want full control:

```python
data["customers"].to_csv("customers.csv", index=False)
data["orders"].to_parquet("orders.parquet", index=False)
```
