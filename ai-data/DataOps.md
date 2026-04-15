# DataOps

> DevOps for data pipelines. Reliable, tested, versioned data that your team can trust. Data quality issues caught before they reach dashboards or models.

---

## Why DataOps

- Data pipelines break silently — bad data looks like good data
- Schema changes upstream break downstream models
- No version control = no rollback when a pipeline corrupts data
- DataOps applies CI/CD discipline to the data layer

---

## Beginner

### dbt — transform data in your warehouse

```sql
-- models/orders_summary.sql
{{ config(materialized='table') }}

SELECT
  customer_id,
  COUNT(*) as order_count,
  SUM(amount) as total_spend,
  MAX(created_at) as last_order_date
FROM {{ ref('stg_orders') }}
WHERE status = 'completed'
GROUP BY customer_id
```

```yaml
# models/schema.yml — tests and documentation
version: 2
models:
  - name: orders_summary
    description: "One row per customer with order aggregates"
    columns:
      - name: customer_id
        description: "Unique customer identifier"
        tests:
          - unique
          - not_null
      - name: total_spend
        tests:
          - not_null
          - dbt_utils.accepted_range:
              min_value: 0
```

```bash
dbt run                    # run all models
dbt test                   # run all tests
dbt run --select orders_summary  # run one model
dbt docs generate && dbt docs serve  # documentation site
dbt lineage                # view data lineage
```

### Airflow — orchestrate pipelines

```python
# dags/orders_pipeline.py
from airflow import DAG
from airflow.operators.bash import BashOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data-team',
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
    'email_on_failure': True,
}

with DAG(
    dag_id='orders_pipeline',
    default_args=default_args,
    schedule='0 6 * * *',        # 6am daily
    start_date=datetime(2024, 1, 1),
    catchup=False,
) as dag:

    extract = BashOperator(
        task_id='extract',
        bash_command='python /opt/scripts/extract_orders.py',
    )

    transform = BashOperator(
        task_id='dbt_transform',
        bash_command='dbt run --select orders+',
    )

    test = BashOperator(
        task_id='dbt_test',
        bash_command='dbt test --select orders+',
    )

    extract >> transform >> test
```

---

## Advanced

### Data contracts

```yaml
# Contract between producer (orders service) and consumer (analytics)
# orders-contract.yaml
name: orders
version: 2.1.0
producer: orders-service-team
consumers: [analytics, ml-team]

schema:
  fields:
    - name: order_id
      type: string
      required: true
      unique: true
    - name: amount
      type: decimal(10,2)
      required: true
      minimum: 0
    - name: status
      type: string
      enum: [pending, completed, cancelled, refunded]

quality:
  freshness:
    max_age_hours: 2
  completeness:
    min_row_count: 1000
  accuracy:
    null_rate_max: 0.01
```

### Data observability

```python
# Great Expectations — data quality as code
import great_expectations as gx

context = gx.get_context()
suite = context.add_expectation_suite("orders_suite")

validator = context.get_validator(
    datasource_name="warehouse",
    data_asset_name="orders",
)

validator.expect_column_values_to_not_be_null("order_id")
validator.expect_column_values_to_be_unique("order_id")
validator.expect_column_values_to_be_between("amount", min_value=0)
validator.expect_column_values_to_be_in_set(
    "status", ["pending", "completed", "cancelled"]
)

validator.save_expectation_suite()
```

### Streaming — Kafka basics

```python
# Producer
from kafka import KafkaProducer
import json

producer = KafkaProducer(
    bootstrap_servers=['kafka:9092'],
    value_serializer=lambda v: json.dumps(v).encode('utf-8')
)

producer.send('orders', {'order_id': '123', 'amount': 99.99, 'status': 'completed'})

# Consumer
from kafka import KafkaConsumer

consumer = KafkaConsumer(
    'orders',
    bootstrap_servers=['kafka:9092'],
    value_deserializer=lambda v: json.loads(v.decode('utf-8')),
    group_id='analytics-consumer',
    auto_offset_reset='earliest',
)

for message in consumer:
    process_order(message.value)
```

---

## Pro

### Data mesh

```
Data mesh shifts from centralized data team to domain ownership:

Old:  All teams send data → Central data team → Warehouses → Consumers
New:  Each domain team owns its data products

Principles:
1. Domain ownership      — orders team owns orders data product
2. Data as a product     — has SLAs, docs, quality guarantees
3. Self-serve platform   — shared infra, each team serves their own
4. Federated governance  — global standards, local implementation
```

### dbt in production

```yaml
# dbt Cloud / CI integration
# .github/workflows/dbt.yml
- name: dbt CI
  run: |
    dbt deps
    dbt compile
    dbt run --target ci --select state:modified+
    dbt test --target ci --select state:modified+
  env:
    DBT_TARGET: ci

# Slim CI — only run modified models and their children
# state:modified+ means "this model and everything downstream"
```

## Resources

| Resource | Level |
|---|---|
| [dbt docs](https://docs.getdbt.com) | All |
| [Airflow docs](https://airflow.apache.org/docs/) | All |
| [Great Expectations docs](https://docs.greatexpectations.io) | Advanced |
| [Fundamentals of Data Engineering](https://www.oreilly.com/library/view/fundamentals-of-data/9781098108298/) | Book |
| [Data Mesh](https://www.datamesh-architecture.com) | Advanced |
