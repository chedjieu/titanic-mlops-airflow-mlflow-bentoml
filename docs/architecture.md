# Architecture

Enterprise reference MLOps platform for Titanic passenger survival prediction.

## High-Level Architecture (HLA)

```mermaid
flowchart TD
  CSV[titanic_data_csv]
  AF[Airflow_train_and_register]
  MLF[MLflow_Registry]
  Bento[BentoML_SurvivalService]
  Prod[kafka_producer]
  Kfk[Kafka_passenger_events]
  Cons[kafka_runner]
  Pred[survival_predictions]
  DLQ[predictions_DLQ]
  Mon[monitor_drift]
  Prom[Prometheus]
  Graf[Grafana]

  CSV --> AF --> MLF --> Bento
  Prod --> Kfk --> Cons
  Cons --> Bento
  Cons --> Pred
  Cons --> DLQ
  Pred --> Mon
  Mon -->|drift_detected| AF
  Bento --> Prom --> Graf
```

**Compose ports:** Airflow `8080` · MLflow `5000` · Bento `3000` · Prometheus `9090` · Grafana `3001` · Kafka `9092`.

## Low-Level Architecture (LLA)

Train → register → serve → stream → monitor (happy path).

```mermaid
sequenceDiagram
  participant AF as Airflow_train_and_register
  participant Train as titanic_mlops_train
  participant MLF as MLflow_Registry
  participant Deploy as deploy_bento_DAG
  participant Bento as SurvivalService_3000
  participant Prod as titanic_produce
  participant Kafka as passenger_events
  participant Cons as kafka_runner
  participant Pred as survival_predictions
  participant Mon as monitor_drift

  AF->>Train: run_training_job
  Train->>MLF: log_metrics_register_model
  Deploy->>MLF: resolve_Production_version
  Deploy->>Bento: build_and_rollout
  Prod->>Kafka: publish_passenger_events
  Cons->>Kafka: consume_events
  Cons->>Bento: REST_infer_survival
  Bento-->>Cons: prediction
  Cons->>Pred: publish_prediction
  Mon->>Pred: PSI_prediction_rate
  alt drift_detected
    Mon->>AF: trigger_train_and_register
  end
```
