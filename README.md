# ML End-to-End Pipeline

Flexible pipeline supporting multiple datasets with auto-detection of task type (classification/regression).

## Available Datasets

| Dataset | Task | Target | Rows | Features | Source |
|---------|------|--------|------|----------|--------|
| `bike_sharing` | Regression | `cnt` (rental count) | ~17k | 16+ (datetime, weather) | UCI |
| `wine_quality` | Classification | `quality` (3-8) | ~6.5k | 12 (physicochemical) | OpenML |
| `adult_income` | Classification | `income` (>50K) | ~48k | 14 (census) | OpenML |
| `ames_housing` | Regression | `SalePrice` | ~2.9k | 80+ (rich housing) | OpenML |

## Quick Start

```bash
# 1. Install dependencies
make install

# 2. Ingest data (choose dataset)
make ingest DATASET=bike_sharing    # or wine_quality, adult_income, ames_housing

# 3. Train model (auto-detects task type)
make train

# 4. Start MLflow UI (optional)
mlflow ui --port 5000

# 5. Serve model locally
make serve

# 6. Test API (auto-discovers features from metadata)
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"hr":12,"temp":0.5,"hum":0.5,"windspeed":0.1,"season":1,"yr":0,"mnth":6,"weekday":2,"weathersit":1,"holiday":0,"workingday":1}'
```

## Docker

```bash
make docker-build
make docker-run
```

## Project Structure

```
├── data/
│   ├── raw/           # Raw downloaded data
│   └── processed/     # Train/val/test splits
├── notebooks/         # EDA and experimentation
├── src/
│   ├── data/ingest.py         # Multi-dataset download + validation
│   ├── models/train.py        # Auto-detects task, trains RF
│   ├── api/main.py            # Dynamic FastAPI from metadata
│   ├── features/, pipeline/, monitoring/
├── tests/
├── docker/
└── k8s/
```

## Key Commands

| Command | Description |
|---------|-------------|
| `make ingest DATASET=bike_sharing` | Download, validate, split |
| `make train` | Train RandomForest, log to MLflow |
| `make serve` | Start FastAPI on port 8000 |
| `make test` | Run pytest with coverage |
| `make lint` | Run ruff linter |
| `make format` | Auto-format with ruff + black |

## How It Works

1. **Ingestion**: `ingest.py` downloads dataset, engineers features (datetime for bike sharing), validates with Great Expectations, splits train/val/test
2. **Training**: `train.py` auto-detects target column & task type (classification vs regression), handles categorical encoding, logs to MLflow
3. **Serving**: `api/main.py` reads `models/metadata.json` to dynamically accept any feature set, returns predictions + probabilities for classification

## Adding New Datasets

1. Add entry to `DATASETS` dict in `src/data/ingest.py`
2. Implement `download_<name>()` function
3. Run `make ingest DATASET=<name>`

## Next Steps

- **Orchestration**: Airflow/Prefect DAGs in `src/pipeline/`
- **Feature engineering**: `src/features/build.py` with sklearn transformers
- **Model registry**: MLflow Model Registry promotion
- **Monitoring**: Evidently drift reports in `src/monitoring/`
- **CI/CD**: GitHub Actions for test → build → deploy
- **Kubernetes**: Deploy with manifests in `k8s/`
