# Getting Started

Start with `generate_from_schema` when you already know the expected table structure.

```python
from great_generator import generate_from_schema

schema = "customer_id int, customer_name string, email string"
df = generate_from_schema(schema, rows=1000)
```

## Optional: using an advisor

Advisors are opt-in. The default is `advisor="none"`, which makes no model calls.

```python
from great_generator import generate_from_schema, infer_generation_plan

plan = infer_generation_plan("customer_id int, customer_name string", advisor="none")
df = generate_from_schema("customer_id int, customer_name string", rows=100, plan=plan)
```

Use advisors to create editable plans or column tags before generation. Generation remains deterministic because it consumes the saved plan.
