# E-Commerce-Shipping-Prediction

Development and Operationalization of Data Science Solutions - E-Commerce Shipping Prediction.

## Deployment

This project deploys the selected `processed/best_model.pkl` model as a FastAPI service.
The evaluation notebook identifies the deployment model as **XGBoost binary**, predicting:

- `1`: Delivered / On Time
- `0`: Not On Time, meaning Delayed or Returned

The service uses `processed/scaler.pkl` when it contains a fitted scaler. In this
checkout, `processed/scaler.pkl` contains only the numeric column names, so the API
falls back to embedded scaler parameters reproduced exactly from the original
notebook preprocessing and the saved `processed/X_train.csv`.

The model receives the same feature order used during training:

```text
Customer_Region, Product_Category, Shipping_Mode, Shipping_Cost,
Delivery_Days, Order_Month, Order_DayOfWeek, Cost_per_Day
```

### Run Locally

Create a fresh environment because the committed `.venv` may point to another machine:

```powershell
python -m venv .deploy-venv
.\.deploy-venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
uvicorn deployment.app:app --reload --host 127.0.0.1 --port 8000
```

Open the API docs at:

```text
http://127.0.0.1:8000/docs
```

### Example Prediction

```powershell
Invoke-RestMethod -Method Post `
  -Uri http://127.0.0.1:8000/predict `
  -ContentType "application/json" `
  -Body '{
    "Customer_Region": "West",
    "Product_Category": "Home",
    "Shipping_Mode": "Standard",
    "Shipping_Cost": 122,
    "Delivery_Days": 10,
    "Order_Date": "2024-05-12"
  }'
```

### Docker

```powershell
docker build -t ecommerce-shipping-prediction .
docker run --rm -p 8000:8000 ecommerce-shipping-prediction
```

### Endpoints

- `GET /health`: service and artifact status
- `POST /predict`: one raw shipment record
- `POST /predict/batch`: multiple raw shipment records
- `POST /predict/processed`: one already-encoded/scaled record
- `POST /predict/processed/batch`: multiple already-encoded/scaled records
- `GET /model-info`: selected model and artifact metadata
- `GET /pipeline/status`: prototype MLOps component status
- `GET /monitoring`: prediction and error monitoring summary
- `GET /metrics`: Prometheus-style deployment metrics

Category mappings follow the original notebook's pandas category codes:

- `Customer_Region`: Central=0, East=1, North=2, South=3, West=4
- `Product_Category`: Beauty=0, Electronics=1, Fashion=2, Grocery=3, Home=4, Sports=5
- `Shipping_Mode`: Express=0, Same Day=1, Standard=2

Full deployment documentation, including the PDF requirement traceability matrix,
impact assessment, deployment plan, test plan, monitoring plan, and maintenance
plan, is available in `docs/deployment.md`.
