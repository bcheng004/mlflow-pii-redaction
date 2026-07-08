# mlflow-pii-redaction

Notebooks demonstrating how to redact PII / sensitive data from [MLflow traces](https://mlflow.org/docs/latest/genai/tracing/observe-with-traces/masking/) on Databricks.

## Notebooks

| Notebook | Description |
|----------|-------------|
| `00-mlflow-experiment-uc-managed.ipynb` | Set up a Unity Catalog–managed MLflow experiment and configure the SQL warehouse used for trace storage. |
| `01-redacting-sensitive-data-from-traces.ipynb` | Redact sensitive data from traces — e-mail addresses, span-scoped filters, and account numbers — including examples using [Presidio](https://microsoft.github.io/presidio/) for PII detection. |

## Requirements

Run on Databricks. Key dependencies (installed in-notebook via `%pip`):

- `mlflow-skinny[databricks]`
- `databricks-sdk`
- `databricks-langchain>=0.19.0`, `langgraph>=1.1.0`
- `presidio_analyzer`, `presidio_anonymizer`, and the spaCy `en_core_web_lg` model

## Getting started

1. Import the notebooks into your Databricks workspace.
2. In `00-mlflow-experiment-uc-managed.ipynb`, set your catalog/schema, experiment name, and SQL warehouse.
3. Work through `01-redacting-sensitive-data-from-traces.ipynb` to apply redaction to your traces.
