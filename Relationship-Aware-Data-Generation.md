# Relationship-Aware Data Generation

Enterprise data is connected. Great Generator keeps generated datasets internally consistent by generating parent tables before child tables.

Examples:

- customers connect to accounts
- accounts connect to transactions
- patients connect to encounters and claims
- orders connect to customers and products
- policies connect to claims
- shipments connect to shipment events

## Referential integrity by default

By default:

```text
orders.customer_id -> customers.customer_id
order_items.order_id -> orders.order_id
transactions.account_id -> accounts.account_id
claims.patient_id -> patients.patient_id
```

Child records use valid parent keys unless you explicitly request anomalies such as orphan foreign keys.

## Relationship-aware descriptive values

Great Generator also keeps related descriptive fields aligned:

```text
customer_name: Emily Carter
email: emily.carter247@example.com
```

not:

```text
customer_name: Emily Carter
email: john.smith@example.com
```

## Custom relational schemas

Use `generate_relational(...)` when you want referential data for your own table set.

```python
from great_generator import generate_relational

data = generate_relational(
    tables={
        "customers": {"schema": "customer_id int primary key, customer_name string", "rows": 1000},
        "orders": {"schema": "order_id int primary key, customer_id int references customers.customer_id", "rows": 10000},
    },
    realism="realistic",
)
```
