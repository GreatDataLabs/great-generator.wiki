# Quickstart

Install Great Generator:

```bash
pip install great-generator
```

Generate a realistic banking dataset:

```python
from great_generator import generate_domain

data = generate_domain(
    "banking",
    scale="small",
    realism="realistic",
)

customers = data["customers"]
accounts = data["accounts"]
transactions = data["transactions"]

print(customers.head())
print(accounts.head())
print(transactions.head())
```

Example customer output:

```text
customer_id | customer_name | email
1           | Emily Carter  | emily.carter247@example.com
2           | Arjun Mehta   | arjun.mehta812@example.com
3           | Sophia Martin | sophia.martin4432@example.com
```

The exact values vary by run unless you pass a seed, but the structure is stable: customers connect to accounts, accounts connect to transactions, and merchant/account/status values come from realistic domain references.

## Use pandas output directly

```python
customers.to_csv("customers.csv", index=False)
transactions.to_parquet("transactions.parquet", index=False)
```

## Use Spark output directly

```python
data = generate_domain("banking", engine="spark", scale="large", realism="realistic")

data["transactions"].write.mode("overwrite").parquet("/tmp/banking/transactions")
```
