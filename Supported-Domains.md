# Supported Domains

Great Generator currently includes these domain packs:

| Domain | Example tables | Common use cases |
|---|---|---|
| `banking` | customers, accounts, transactions, cards, merchants, fraud_events, cdc_customer_changes | fraud analytics, CDC pipelines, transaction monitoring |
| `ecommerce` | customers, products, orders, order_items, payments, shipments, returns | BI dashboards, fulfillment demos, returns analysis |
| `healthcare` | patients, providers, facilities, encounters, claims, prescriptions, lab_results | claims demos, patient journey analytics, EHR-style examples |
| `insurance` | customers, agents, policies, claims, premium_payments, risk_assessments | claims processing, policy analytics, risk scoring |
| `telecom` | customers, plans, devices, subscriptions, usage_events, invoices | usage analytics, churn demos, billing tests |
| `automotive` | customers, dealers, vehicles, sales, service_appointments | connected vehicle and dealer analytics |
| `energy` | customers, sites, meters, rate_plans, usage_readings, outages | smart meter and utility demos |
| `manufacturing` | suppliers, plants, products, work_orders, quality_inspections | factory analytics and quality demos |
| `logistics` | shippers, warehouses, carriers, shipments, shipment_events | shipment tracking and supply-chain dashboards |
| `media` | users, content_titles, subscriptions, viewing_events, ad_campaigns | streaming, gaming, and ad analytics |
| `public_sector` | residents, agencies, programs, applications, cases, payments | government program and services demos |
| `hospitality` | customers, properties, rooms, reservations, stays, payments | travel dashboards and booking analytics |
| `saas` | organizations, users, plans, subscriptions, features, usage_events | product analytics, MRR demos, support analytics |

List domains programmatically:

```python
from great_generator import list_domains

print(list_domains())
```
