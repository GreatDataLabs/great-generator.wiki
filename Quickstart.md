# Quickstart

The current schema-first quickstart is maintained at:

**[Quick Start with generate_from_schema](Quick-Start-with-generate_from_schema)**

```python
from great_generator import generate_from_schema

df = generate_from_schema(
    {
        "customer_id": "string",
        "customer_name": "string",
        "email": "string",
        "age": "int",
        "created_at": "datetime",
    },
    rows=1000,
)
```

Use `generate_domain` later when you need ready-made related tables for a demonstration or learning exercise.
