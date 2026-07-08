# mlflow-pii-redaction

Notebooks demonstrating how to redact PII / sensitive data from [MLflow traces](https://mlflow.org/docs/latest/genai/tracing/observe-with-traces/masking/) on Databricks.

## Overview

When you instrument a GenAI application with MLflow Tracing, span inputs and outputs may capture sensitive information — e-mail addresses, account numbers, names, credit-card numbers, and other PII. MLflow lets you **mask this data client-side, before traces are exported to the backend**, so the sensitive data never leaves your application.

These notebooks work through the patterns from the official MLflow guide, [Redacting Sensitive Data from Traces](https://mlflow.org/docs/latest/genai/tracing/observe-with-traces/masking/), and run them end-to-end on Databricks with a Unity Catalog–managed MLflow experiment.

## How it works

Redaction is implemented with **span processors** — filter functions that receive each span, mutate it in place, and return nothing. They are registered with `mlflow.tracing.configure` and applied sequentially to every span before it is exported:

```python
from mlflow.entities.span import Span

def filter_function(span: Span) -> None:
    # read span.inputs / span.outputs, redact, then write back
    span.set_inputs(...)
    span.set_outputs(...)

mlflow.tracing.configure(span_processors=[filter_function])
```

Key points:

- Filtering happens **client-side**, so unredacted data is never transmitted or stored.
- Multiple processors run **in order**; each receives the span as mutated by the previous one.
- Processors apply to **every span** in a trace, including nested spans from framework integrations (LangChain / LangGraph).
- Use `span.span_type` to apply different logic to different kinds of spans (LLM, tool, agent, etc.).

## Notebooks

| Notebook | Description |
|----------|-------------|
| `00-mlflow-experiment-uc-managed.ipynb` | Create a Unity Catalog–managed MLflow experiment and configure the SQL warehouse used for trace storage. Produces the `experiment_id` used by the second notebook. |
| `01-redacting-sensitive-data-from-traces.ipynb` | Register span processors to redact sensitive data from traces, following the three examples below, plus how to reset the filters. |

### What `01-redacting-sensitive-data-from-traces.ipynb` covers

**Example 1 — Redacting an e-mail address**
Uses a regex to match e-mail addresses in a span's inputs and replace them with `[REDACTED]` via `span.set_inputs(...)`. Registered with `mlflow.tracing.configure(span_processors=[redact_email])`.

**Example 2 — Applying a filter to particular spans**
Redacts a bank account number, but only within the relevant spans by branching on `span.span_type`. Walks the message/tool-call/choice payload structure (`redact_messages`, `_redact_tool_calls`, `_redact_choices`, …) so account numbers are scrubbed wherever they appear in the conversation. Registered as `filter_bank_account_number`.

**Example 3 — Redacting PII with Microsoft Presidio**
Goes beyond regex using [Presidio](https://microsoft.github.io/presidio/): an `AnalyzerEngine` detects entities (PERSON, EMAIL_ADDRESS, CREDIT_CARD, …) and an `AnonymizerEngine` rewrites them. Wrapped in a `filter_pii` span processor over a customer-support agent trace.

**Resetting the filters**
Clear all registered processors when you no longer want redaction:

```python
mlflow.tracing.configure(span_processors=[])   # remove all processors
# or
mlflow.tracing.reset()                          # reset tracing configuration
```

## Requirements

Run on Databricks. Key dependencies (installed in-notebook via `%pip`):

- `mlflow-skinny[databricks]`
- `databricks-sdk`
- `databricks-langchain>=0.19.0`, `langgraph>=1.1.0`
- `presidio_analyzer`, `presidio_anonymizer`, and the spaCy `en_core_web_lg` model

## Getting started

1. Import both notebooks into your Databricks workspace.
2. Run `00-mlflow-experiment-uc-managed.ipynb` to set your catalog/schema, experiment name, and SQL warehouse, and note the resulting `experiment_id`.
3. In `01-redacting-sensitive-data-from-traces.ipynb`, set `experiment_id` (and the warehouse id), then work through Examples 1–3 to apply redaction to your traces.
4. Inspect the traces in the MLflow experiment UI to confirm the sensitive values are masked.

## Reference

- [MLflow — Redacting Sensitive Data from Traces](https://mlflow.org/docs/latest/genai/tracing/observe-with-traces/masking/)
- [MLflow Tracing on Databricks](https://docs.databricks.com/aws/en/mlflow/experiments)
- [Microsoft Presidio](https://microsoft.github.io/presidio/)
