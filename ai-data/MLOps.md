# MLOps

> DevOps for machine learning. Train, version, deploy, and monitor ML models in production. Models degrade silently — MLOps catches that before it hurts users.

---

## Why ML is different from regular software

```
Software:  code + config → deploy → runs the same forever
ML:        code + data + model weights → deploy → degrades as world changes

Extra problems in ML:
- Data drift      — input distribution shifts over time
- Model drift     — predictions degrade without code changes
- Experiment tracking — 1000 experiments, which was best?
- Reproducibility  — same data + code must give same model
- GPU infra        — training is expensive, must be managed
```

---

## Beginner

### Experiment tracking with MLflow

```python
import mlflow
import mlflow.sklearn
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

mlflow.set_tracking_uri("http://mlflow:5000")
mlflow.set_experiment("churn-prediction")

with mlflow.start_run(run_name="rf-v1"):
    # Log parameters
    mlflow.log_param("n_estimators", 100)
    mlflow.log_param("max_depth", 5)

    # Train
    model = RandomForestClassifier(n_estimators=100, max_depth=5)
    model.fit(X_train, y_train)

    # Log metrics
    accuracy = accuracy_score(y_test, model.predict(X_test))
    mlflow.log_metric("accuracy", accuracy)
    mlflow.log_metric("f1", f1_score(y_test, model.predict(X_test)))

    # Log model
    mlflow.sklearn.log_model(model, "model")

# Compare runs in MLflow UI at http://mlflow:5000
```

### Model serving

```python
# Serve MLflow model as REST API
mlflow models serve -m "models:/churn-model/Production" -p 5001

# Call it
curl -X POST http://localhost:5001/invocations \
  -H "Content-Type: application/json" \
  -d '{"inputs": [[0.5, 1.2, 3.4, 0.8]]}'
```

---

## Advanced

### Feature store — Feast

```python
# Define features
from feast import FeatureStore, Entity, FeatureView, Field
from feast.types import Float32, Int64

customer = Entity(name="customer_id", join_keys=["customer_id"])

customer_features = FeatureView(
    name="customer_features",
    entities=[customer],
    ttl=timedelta(days=7),
    schema=[
        Field(name="total_orders", dtype=Int64),
        Field(name="avg_order_value", dtype=Float32),
        Field(name="days_since_last_order", dtype=Int64),
    ],
    source=BigQuerySource(table="myproject.feast.customer_stats"),
)

# Training — get historical features
store = FeatureStore(repo_path=".")
training_df = store.get_historical_features(
    entity_df=entity_df,
    features=["customer_features:total_orders", "customer_features:avg_order_value"],
).to_df()

# Serving — get real-time features
features = store.get_online_features(
    features=["customer_features:total_orders"],
    entity_rows=[{"customer_id": "123"}],
).to_dict()
```

### Drift detection — Evidently

```python
from evidently.report import Report
from evidently.metric_preset import DataDriftPreset, ClassificationPreset

report = Report(metrics=[DataDriftPreset(), ClassificationPreset()])
report.run(reference_data=train_df, current_data=prod_df)
report.save_html("drift_report.html")

# Schedule in Airflow and alert if drift detected
if report.as_dict()['metrics'][0]['result']['dataset_drift']:
    send_alert("Data drift detected — trigger retraining")
    trigger_retraining_dag()
```

### CI for ML — model testing in pipeline

```yaml
# .github/workflows/ml-ci.yml
- name: Run model tests
  run: |
    pytest tests/model/
    python -c "
    import mlflow
    model = mlflow.sklearn.load_model('models:/churn-model/Staging')
    accuracy = evaluate(model, test_data)
    assert accuracy > 0.85, f'Model accuracy {accuracy} below threshold'
    "

- name: Compare with production model
  run: |
    python scripts/compare_models.py \
      --challenger models:/churn-model/Staging \
      --champion models:/churn-model/Production \
      --metric accuracy \
      --threshold 0.01   # challenger must be >= 1% better
```

---

## Pro

### ML platform design

```
Components of a mature ML platform:

Feature store        — Feast, Tecton, Hopsworks
Experiment tracking  — MLflow, Weights & Biases, Neptune
Model registry       — MLflow Registry, SageMaker Model Registry
Training orchestration — Kubeflow Pipelines, Metaflow, Ray
Model serving        — Seldon Core, BentoML, Triton, KServe
Monitoring           — Evidently, WhyLabs, Arize
Data versioning      — DVC, LakeFS

Each component can be swapped. Build on open standards.
```

### GPU infra with Ray

```python
import ray
from ray import train
from ray.train.torch import TorchTrainer

ray.init()

def train_func(config):
    model = build_model(config)
    for epoch in range(config["epochs"]):
        loss = train_epoch(model, config)
        train.report({"loss": loss})

trainer = TorchTrainer(
    train_func,
    scaling_config=train.ScalingConfig(
        num_workers=4,
        use_gpu=True,
    ),
    run_config=train.RunConfig(
        name="churn-training-run",
    ),
)

result = trainer.fit()
```

## Resources

| Resource | Level |
|---|---|
| [MLflow docs](https://mlflow.org/docs) | All |
| [Weights & Biases](https://docs.wandb.ai) | All |
| [Feast docs](https://docs.feast.dev) | Advanced |
| [Evidently docs](https://docs.evidentlyai.com) | Advanced |
| [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning/9781098107956/) | Book |
| [Made With ML](https://madewithml.com) | Free course |
