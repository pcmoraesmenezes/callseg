# callseg

[Português](README.pt-BR.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/header-dark.png">
  <img src="docs/images/header-light.png" alt="Calls classified wrong out of 2,027 in the test set: DistilBERT 68, frozen MiniLM 47, calibrated linear SVM 16" width="846">
</picture>

Give it the transcript of a call center conversation and it answers with:

1. the **sector** (`automotive`, `home_service` or `medicare`), from a supervised classifier;
2. the **subgroup** inside that sector (for example, "Pets: day care, boarding and billing"), found without labels by clustering.

Around the model there is everything it takes to keep one running: an API, a demo page, a layered database, BI dashboards, experiment tracking, and a retraining pipeline that only promotes a new model when it beats the current one.

**[Try the demo](https://callseg.waynefoundations.com/demo/)**: paste a transcript or drop the JSON of a call.

## Results

The test set has 2,027 calls that were never used to choose anything.

| Model | Macro F1 | Wrong calls |
|---|---|---|
| Best of the random search | 99.31% | 14 |
| **Calibrated linear SVM (in production)** | **99.21%** | **16** |
| Logistic regression | 99.15% | 17 |
| Vote of four models | 99.15% | 17 |
| Frozen MiniLM and logistic regression | 97.66% | 47 |
| Fine-tuned DistilBERT (1 epoch, 128 tokens, CPU) | 96.43% | 68 |

The top models are tied (McNemar test), so the simplest and fastest one won. The two language models ran on a small CPU budget, so their numbers are not a ceiling for that family.

When the model is unsure, it says so: the `low_confidence` flag marks 3.7% of the calls and catches 12 of the 16 mistakes. The subgroups have no human labels to be checked against, so they are measured by stability and are a useful partition, not a truth. The [model card](docs/reports/MODEL_CARD.md) has the full picture.

## Architecture

```mermaid
flowchart LR
    B[Demo page] --> A[FastAPI]
    A -->|summary and hash| O[(ops)]
    F[Transcripts] --> BR[(bronze)] --> S[(silver)] --> G[(gold)]
    S --> T[train] --> P{gate} -->|better than current| M[Model]
    M --> A
    O --> D[Drift check]
    G --> BI[Metabase]
    O --> BI
    T --> ML[MLflow]
```

One PostgreSQL holds every layer, and one modular application serves and trains. Kubernetes and microservices were [considered and left out](docs/adr/0015-kubernetes-nao-adotado.md).

| Live service | Address |
|---|---|
| Demo page | https://callseg.waynefoundations.com/demo/ |
| Interactive API documentation | https://callseg.waynefoundations.com/docs |
| BI dashboards (Metabase): [data](https://bi.waynefoundations.com/dados), [models](https://bi.waynefoundations.com/modelos), [operation](https://bi.waynefoundations.com/operacao) | https://bi.waynefoundations.com/ |
| MLflow and Airflow, behind a password | https://mlflow.waynefoundations.com/ |

This is a personal installation and may be offline at times. MLflow and Airflow ask for a password because anyone inside could delete runs and models.

## Running it

You need Docker and [uv](https://docs.astral.sh/uv/). The dataset belongs to a third party and is not in the repository, but the tests use a synthetic model and run without it.

```bash
cp .env.example .env            # change the passwords
make install                    # Python environment
make test                       # 52 tests, no dataset needed
make up                         # database, migrations and API at http://127.0.0.1:8010
make ingest train promote       # data to model, with the dataset in data/<sector>/*.json
```

`make help` lists every command.

```bash
curl -s "localhost:8010/segment?explain=true" -H 'Content-Type: application/json' \
  -d '{"text": "Thank you for calling. I need to book my dog for boarding next weekend..."}'
```

| Route | What it does |
|---|---|
| `POST /segment` | One call: sector, subgroup, confidence and, with `?explain=true`, the terms behind the decision |
| `POST /segment/batch` | Up to 50 calls, answered in the same order |
| `GET /subgroups` | The subgroups of each sector |
| `GET /recent` | Last answers, metadata only |
| `GET /health` | Version of the current model and of the candidate in shadow mode |
| `GET /metrics` | Prometheus metrics |

## Life of a model

```
make ingest      files -> bronze -> silver -> dataset version
make train       trains a candidate on the development calls
make promote     compares it with the current model and promotes it if it passes the gate
make score       scores the silver layer, which feeds the dashboards
make drift       compares recent API traffic with the reference saved with the model
```

Airflow runs the same steps on a schedule: weekly retraining and a drift check every 15 minutes. A candidate can also run in shadow mode, answering in parallel without being shown.

## Where things are

| Folder | Content |
|---|---|
| `src/call_segmenter/` | The library: data, models, training, monitoring, database, pipelines and command line |
| `backend/app/` | FastAPI: routes, service, schemas and settings |
| `frontend/` | The demo page, in plain HTML, CSS and JavaScript |
| `airflow/dags/` | Retraining and drift |
| `notebooks/` | The experiments behind the choices |
| `tests/` | Tests with a synthetic model |
| `docs/` | Architecture, [15 decision records](docs/adr/), guides and reports |

The documents inside `docs/` are in Portuguese.

## Privacy

The transcript is never stored nor logged: the database keeps only a summary of the prediction and a hash of the text. The dashboards read through a database role that can only see aggregates.
