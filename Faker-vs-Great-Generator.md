# Faker vs Great Generator

Faker creates individual fake values.

Great Generator creates connected enterprise-style datasets.

| Capability | Faker | Great Generator |
|---|---:|---:|
| Generate a name | Yes | Yes |
| Generate an email | Yes | Yes |
| Generate connected customers/accounts/transactions | No | Yes |
| Maintain PK/FK relationships | No | Yes |
| Generate CDC records | No | Yes |
| Inject data anomalies | No | Yes |
| Export to Parquet/Delta | No | Yes |
| Support Pandas/Spark workflows | Limited | Yes |
| Support domain packs | No | Yes |

Use Faker when you need a few individual values. Use Great Generator when you need a small synthetic enterprise system that can be queried, joined, exported, tested, and demonstrated.
