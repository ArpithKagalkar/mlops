# Deployment Documentation

## Source Requirements

The deployment work follows the two assignment documents:

- `STP_ecommerce.pdf`: requires preparing and executing deployment of the ML-powered system, including testing, and demonstrating use, monitoring, and maintenance for the prototype.
- `DSPM_material_STP.pdf`: defines deployment as impact assessment, deployment plan, deployment test, monitoring and maintenance planning, and business integration through a serving component. It also states that the deployed solution should be treated as an ML production pipeline, not only a standalone model.

## Previous Deployment Audit

The previous deployment version contained:

- FastAPI serving component in `deployment/app.py`
- Dockerfile for container execution
- README commands for local execution and Docker
- Prediction endpoints for raw and already processed inputs

The previous version did not yet cover all deployment-stage expectations:

- no formal impact assessment
- no deployment test suite
- no CI/CD workflow
- no monitoring component
- no utilization demonstration
- no maintenance or retraining plan
- no architecture/process documentation
- no explicit mapping to feature store, model registry, model metadata store, serving component, and monitoring component

The implementation now adds those missing artifacts.

## Selected Model for Deployment

The evaluation notebook selected `XGBoost binary` for deployment. The model predicts:

- `1`: Delivered / On Time
- `0`: Not On Time, combining Delayed and Returned

Production artifacts:

- Model registry artifact: `processed/best_model.pkl`
- Feature store prototype: `processed/X_train.csv`, `processed/X_test.csv`, `processed/y_train_binary.csv`, `processed/y_test_binary.csv`
- Model metadata store prototype: `processed/model_comparison_all.csv`, `processed/mlflow_runs_export.csv`, `processed/threshold_sweep.csv`
- Serving component: `deployment/app.py`
- Monitoring component: `/monitoring`, `/metrics`, and `runtime/prediction_log.jsonl`
- ML production pipeline script: `scripts/run_production_pipeline.py`

Known artifact issue: `processed/scaler.pkl` contains only numeric column names, not a fitted scaler object. To keep deployment reproducible, the API embeds scaler parameters reconstructed exactly from the original notebook preprocessing and the saved `processed/X_train.csv`.

## Impact Assessment

Managerial impact:

- Domain users can test shipment on-time predictions through an API instead of notebooks.
- The prototype supports repeatable deployment demonstrations for the MLOps project.
- The binary framing simplifies business interpretation: on-time versus not on-time.
- The dataset has limited predictive signal, so predictions should be treated as prototype decision support, not an automated operational decision system.

Technical impact:

- The notebook-only workflow is converted into a service with versioned dependencies.
- The model artifact is loaded once at application startup.
- The API exposes health, model metadata, prediction, monitoring, and pipeline status endpoints.
- Docker enables consistent deployment across machines.
- CI tests verify that the deployment interface remains usable.
- Runtime prediction logs allow basic post-deployment monitoring.

Risks and mitigations:

- Broken scaler artifact: mitigated by embedded scaler parameters and documented limitation.
- Model performance limitations: mitigated by monitoring prediction distribution and documenting retraining triggers.
- Input drift: mitigated by logging aggregate predictions and defining drift checks for future maintenance.
- Operational failure: mitigated by `/health`, `/pipeline/status`, tests, and smoke-test script.

## Deployment Architecture

```mermaid
flowchart LR
    repo[Source Code Repository] --> ci[CI/CD Workflow]
    ci --> tests[Deployment Tests]
    repo --> docker[Docker Image]
    features[Feature Store Prototype\nprocessed CSV files] --> api[Serving Component\nFastAPI]
    registry[Model Registry Prototype\nbest_model.pkl] --> api
    metadata[Model Metadata Store\ncomparison and MLflow exports] --> api
    api --> users[Domain Users\nAPI docs and REST clients]
    api --> monitor[Monitoring Component\n/monitoring and /metrics]
    api --> logs[Prediction Log\nruntime/prediction_log.jsonl]
    monitor --> maintenance[Maintenance and Retraining Plan]
```

## ML Production Pipeline Mapping

The prototype maps the process-model components as follows:

| Process-model component | Repository implementation |
| --- | --- |
| Source code repository | Git repository containing notebooks, API, tests, docs, and Dockerfile |
| CI/CD component | `.github/workflows/deployment-ci.yml` |
| Feature store | `processed/*.csv` feature and target artifacts |
| Model registry | `processed/best_model.pkl` |
| Model metadata store | `processed/model_comparison_all.csv`, `processed/mlflow_runs_export.csv`, `processed/threshold_sweep.csv` |
| ML production pipeline | `scripts/run_production_pipeline.py`, which validates feature artifacts, trains a candidate model, evaluates it, and optionally promotes it |
| Serving component | FastAPI app in `deployment/app.py` |
| Monitoring component | `/monitoring`, `/metrics`, prediction JSONL log |
| Deployment and support plan | this document |

## Deployment Plan

1. Confirm selected model and artifacts.
   - Check `processed/best_model.pkl`.
   - Check model metadata in `processed/model_comparison_all.csv`.
   - Check selected threshold in `processed/threshold_sweep.csv`.

2. Prepare environment.
   ```powershell
   python -m venv .deploy-venv
   .\.deploy-venv\Scripts\Activate.ps1
   python -m pip install --upgrade pip
   pip install -r requirements-dev.txt
   ```

3. Run deployment tests.
   ```powershell
   pytest tests/test_deployment_api.py
   ```

4. Run the prototype ML production pipeline.
   ```powershell
   python scripts/run_production_pipeline.py --quick
   ```
   Use `--promote` only after reviewing candidate metrics and deciding to replace
   `processed/best_model.pkl`.

5. Run local serving component.
   ```powershell
   uvicorn deployment.app:app --host 127.0.0.1 --port 8000
   ```

6. Execute smoke test.
   ```powershell
   python scripts/smoke_test_deployment.py --base-url http://127.0.0.1:8000
   ```

7. Build and run Docker image.
   ```powershell
   docker build -t ecommerce-shipping-prediction .
   docker run --rm -p 8000:8000 ecommerce-shipping-prediction
   ```

8. Demonstrate business integration.
   - Open `http://127.0.0.1:8000/docs`.
   - Execute `GET /health`.
   - Execute `POST /predict`.
   - Execute `GET /monitoring`.
   - Execute `GET /pipeline/status`.

9. Monitor prototype utilization.
   - Review `/monitoring`.
   - Review `/metrics`.
   - Review `runtime/prediction_log.jsonl`.

10. Rollback plan.
   - Stop current service.
   - Restore previous `processed/best_model.pkl` from version control or backup.
   - Rerun tests and smoke test.
   - Restart serving component or container.

## Deployment Test Plan

Automated tests are implemented in `tests/test_deployment_api.py`.

Covered checks:

- service health endpoint
- raw prediction endpoint
- processed-feature prediction endpoint
- batch prediction endpoint
- invalid input rejection
- monitoring counter updates
- pipeline status endpoint
- model metadata endpoint
- metrics endpoint

Manual smoke test:

```powershell
python scripts/smoke_test_deployment.py --base-url http://127.0.0.1:8000
```

Acceptance criteria:

- `/health` returns `status=ok`.
- `/predict` returns prediction label, probability, and threshold.
- `/monitoring` changes after predictions are made.
- `/pipeline/status` shows feature store, model registry, metadata store, serving, and monitoring components.
- CI workflow can run the deployment test suite.

## Monitoring and Utilization Plan

Monitoring endpoints:

- `GET /monitoring`: JSON summary for request counts, prediction counts, class distribution, errors, average predicted on-time probability, and recent predictions.
- `GET /metrics`: Prometheus-style metrics for integration with monitoring tools.
- `GET /pipeline/status`: operational view of source/artifact/serving/monitoring components.
- `GET /model-info`: model and artifact metadata.

Runtime log:

- Path: `runtime/prediction_log.jsonl`
- Content: timestamp, endpoint, input count, predicted labels, average probability, threshold.

Suggested monitoring checks:

- prediction error count should stay near zero
- prediction class distribution should not collapse to one class unexpectedly
- average on-time probability should not shift sharply without business explanation
- artifact paths in `/pipeline/status` should exist
- service health should return `ok`

Utilization demonstration:

1. Start the service.
2. Use Swagger UI at `/docs` as the domain-user interface.
3. Submit a sample shipment to `/predict`.
4. Show that `/monitoring` records the prediction event.
5. Show `/metrics` for machine-readable operational monitoring.

## Maintenance and Retraining Plan

Retraining triggers:

- new labeled shipment data becomes available
- prediction distribution changes strongly from evaluation distribution
- model performance drops on newly labeled data
- business rules or delivery process changes
- artifact corruption or dependency incompatibility is detected

Maintenance workflow:

1. Collect new shipment records with final delivery status.
2. Rerun data validation and preprocessing.
3. Rebuild feature store artifacts.
4. Train candidate models.
5. Evaluate against current production model.
6. Register candidate model and metadata.
7. Promote model only if it improves the selected business metric and passes deployment tests.
8. Rebuild Docker image.
9. Run smoke test and deployment tests.
10. Release new service version.
11. Monitor predictions and errors after release.

Promotion criteria:

- candidate model must pass functional API tests
- candidate model must have documented evaluation metrics
- candidate model must be reproducible from committed code and artifacts
- selected threshold must be documented
- rollback artifact must be available

## Traceability Matrix

| PDF deployment expectation | Implemented artifact |
| --- | --- |
| Prepare deployment | `deployment/app.py`, `requirements.txt`, `Dockerfile`, deployment plan |
| Execute deployment | local Uvicorn command, Docker command, smoke-test script |
| Include deployment testing | `tests/test_deployment_api.py`, `requirements-dev.txt`, CI workflow |
| Serving component | FastAPI endpoints `/predict`, `/predict/batch`, `/docs` |
| Impact assessment | Impact Assessment section in this document |
| Deployment plan | Deployment Plan section in this document |
| Monitoring plan | Monitoring and Utilization Plan section, `/monitoring`, `/metrics` |
| Maintenance plan | Maintenance and Retraining Plan section |
| Business integration | Swagger UI and REST API demonstration |
| ML production pipeline, not only model | `scripts/run_production_pipeline.py`, pipeline status endpoint, and component mapping |
| Feature store | `processed/X_train.csv`, `processed/X_test.csv`, target CSVs |
| Model registry | `processed/best_model.pkl` |
| Model metadata store | `processed/model_comparison_all.csv`, `processed/mlflow_runs_export.csv` |
| CI/CD component | `.github/workflows/deployment-ci.yml` |
| Utilization demonstration | `/docs`, `/predict`, `/monitoring`, `/metrics`, smoke-test script |

## Commands Summary

```powershell
pip install -r requirements-dev.txt
pytest tests/test_deployment_api.py
python scripts/run_production_pipeline.py --quick
uvicorn deployment.app:app --host 127.0.0.1 --port 8000
python scripts/smoke_test_deployment.py --base-url http://127.0.0.1:8000
docker build -t ecommerce-shipping-prediction .
docker run --rm -p 8000:8000 ecommerce-shipping-prediction
```
