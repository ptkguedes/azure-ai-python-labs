# Azure AI Python Labs

A compact Python lab that calls Azure AI Text Analytics for sentiment, and falls back to a local simulation when credentials are not set.

## Overview

`src/main.py` is a command-line script, not a web service. It builds a Text Analytics client, analyzes a short list of Portuguese sentences, and prints each result in a fixed format:

- the original text
- a sentiment label in Portuguese: `POSITIVO`, `NEUTRO`, or `NEGATIVO`
- confidence scores for `Positive`, `Neutral`, and `Negative` (four decimal places)

When `AZURE_AI_ENDPOINT` or `AZURE_AI_KEY` is missing, empty, or still equal to the placeholder in `.env.example`, the script does not call Azure. It logs a warning and uses a local stand-in that returns the same printed shape, so you can run the lab without a provisioned resource.

This repository currently contains this sentiment lab only.

## Tech stack

- Python (CI uses 3.10)
- `azure-ai-textanalytics` `>=5.3.0`
- `azure-core` `>=1.28.0`
- `python-dotenv` `>=1.0.0` to load a `.env` file at the repo root

`.env` is gitignored. There is no Docker setup and no test suite. GitHub Actions (`.github/workflows/python-app.yml`) installs the requirements and runs `python -m py_compile src/main.py` on pushes and pull requests to `main`.

## How it works

```mermaid
flowchart TD
    ENV[".env: AZURE_AI_ENDPOINT and AZURE_AI_KEY"] --> GC["get_client()"]
    GC -->|missing, empty, or placeholder| SIM["ClienteSimulacao<br/>keyword heuristic"]
    GC -->|real endpoint and key| AZ["TextAnalyticsClient<br/>analyze_sentiment language=pt"]
    SIM --> OUT["Print text, label, and scores"]
    AZ --> OUT
    AZ -->|network or HTTP client error| ERR["Message: could not reach Azure"]
    AZ -->|per-document is_error| DOC["Print the Azure error code and message"]
```

The default sentences in `if __name__ == "__main__"` are:

1. `"O atendimento foi excelente e fiquei muito feliz com o resultado."`
2. `"A entrega atrasou e a experiência foi péssima."`

Against a live resource, the script calls `client.analyze_sentiment(textos, language="pt")`. The label comes from Azure's `sentiment` field (`positive` / `neutral` / `negative`). If that value is unexpected, the script picks the label with the highest confidence score.

In simulation mode, a small Portuguese keyword check decides the label and returns fixed scores:

- negative stems such as `péssim`, `ruim`, `atras`, `problema` → `negative` (0.07 / 0.13 / 0.80)
- positive stems such as `excelente`, `feliz`, `ótim`, `bom`, `adorei` → `positive` (0.86 / 0.10 / 0.04)
- otherwise → `neutral` (0.15 / 0.70 / 0.15)

Connection failures (`ServiceRequestError`, `ServiceResponseError`, `ConnectionError`, `TimeoutError`, `OSError`) print an error and stop without crashing. A failed individual document prints the Azure error code and message, then continues with the next sentence.

## How to run locally

```bash
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Copy the example env file and, if you want to call Azure, replace the placeholders with your resource endpoint and key:

```bash
cp .env.example .env
```

```
AZURE_AI_ENDPOINT=https://seu-recurso.cognitiveservices.azure.com/
AZURE_AI_KEY=sua_chave_de_api_aqui
```

`src/main.py` loads `.env` from the repository root (one directory above the script). Leave the placeholders as they are, or skip creating `.env`, to stay in simulation mode.

```bash
python3 src/main.py
```

Example output in simulation mode (the second sentence matches a negative keyword):

```
Texto: O atendimento foi excelente e fiquei muito feliz com o resultado.
Sentimento: POSITIVO
Positive: 0.8600
Neutral: 0.1000
Negative: 0.0400

Texto: A entrega atrasou e a experiência foi péssima.
Sentimento: NEGATIVO
Positive: 0.0700
Neutral: 0.1300
Negative: 0.8000
```

Scores from a live Azure call will differ. Do not commit a real key; keep using the placeholders in `.env.example`.

## Project structure

```
.
├── .env.example                 # Placeholder endpoint and key
├── .gitignore                   # Ignores venv/ and .env
├── requirements.txt
├── src/
│   ├── __init__.py
│   └── main.py                  # Client setup, simulation, and CLI entrypoint
└── .github/workflows/python-app.yml
```
