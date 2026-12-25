# SE4ML Assignment I - Automated Loan Credit Risk Assessment

This repository contains the implementation and supporting report for **AIMLZG546:
Software Engineering for Machine Learning, Assignment I** by **Group 7** at BITS
Pilani WILP.

The project demonstrates an executable, end-to-end machine-learning system for
automated loan underwriting. It includes data validation, preprocessing,
champion-versus-challenger model training, versioned credit policies,
FastAPI-based request handling, gateway routing, audit logging, fairness
monitoring, and model-promotion evaluation.

## Repository contents

| File | Description |
| --- | --- |
| [`Group7.ipynb`](Group7.ipynb) | Main executable notebook containing the complete implementation, architecture traceability, training and evaluation, API scenarios, and quality-requirement checks. |
| [`Group7.pdf`](Group7.pdf) | PDF report submitted for the assignment, including the system architecture and assignment analysis. |
| [`Assignment I (1).pdf`](Assignment%20I%20%281%29.pdf) | Original assignment specification. |
| [`README.md`](README.md) | Repository overview and usage information. |

## What the notebook implements

The notebook is organized into the following areas:

1. **Data ingestion and validation** - loads the German Credit (Statlog) data,
   validates its schema and value domains, and records a SHA-256 fingerprint.
2. **Feature engineering** - applies numeric scaling and categorical
   one-hot encoding through versioned preprocessing pipelines.
3. **Champion-challenger training** - compares Logistic Regression with a
   calibrated Random Forest using cross-validation and holdout evaluation.
4. **Credit-policy bands** - separates approvals, manual reviews, and declines
   in configuration rather than embedding decisions in the ML model.
5. **Model registry** - serializes, fingerprints, and loads trained artifacts
   with integrity verification.
6. **Architecture patterns** - separates business rules from ML inference and
   routes requests through a champion-challenger gateway.
7. **Gateway resilience** - implements sticky canary routing, timeouts, a circuit
   breaker, fallback chains, and latency metrics.
8. **Auditability** - maintains an append-only, hash-chained decision ledger.
9. **API workflow** - exposes the loan application flow with Pydantic validation,
   API-key authorization, correlation IDs, and FastAPI test scenarios.
10. **Monitoring and promotion** - checks fair-lending behavior, quality
    requirements, operational limits, and the model-promotion decision.

## Running the notebook

Open `Group7.ipynb` in Jupyter Notebook, JupyterLab, VS Code, or another
compatible notebook environment and run all cells from the beginning.

The notebook uses the German Credit dataset embedded directly in the notebook,
so it does not require a network data download. It creates local runtime
artifacts such as model registry entries, logs, and reports while executing.

The notebook uses Python with common data-science and ML libraries, including
NumPy, pandas, scikit-learn, joblib, Matplotlib, FastAPI, Pydantic, and httpx.
