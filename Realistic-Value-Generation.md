# Realistic Value Generation

Great Generator supports two modes:

```python
generate_domain("banking", realism="placeholder")
generate_domain("banking", realism="realistic")
```

`placeholder` mode keeps simple deterministic values for debugging. `realistic` mode produces demo-ready values.

## What realistic mode can generate

- realistic names
- emails derived from names
- phone numbers
- street addresses
- cities, states, and postal codes
- company names
- merchant names
- product names
- provider and facility names
- account types
- transaction types
- order statuses
- claim statuses
- domain-specific reference values

## Name/email consistency

Great Generator keeps related descriptive fields consistent:

```text
customer_name: Emily Carter
email: emily.carter247@example.com
```

It avoids mismatches such as:

```text
customer_name: Emily Carter
email: john.smith@example.com
```

## Faker usage

Faker is used internally where helpful, especially in pandas mode. Great Generator is not just a Faker wrapper: it adds domain packs, relationships, CDC, anomalies, scale profiles, pandas/Spark engines, and export behavior.

## Reproducibility

```python
data1 = generate_domain("banking", realism="realistic", seed=42)
data2 = generate_domain("banking", realism="realistic", seed=42)

assert data1["customers"].equals(data2["customers"])
```
