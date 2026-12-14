## Selected Projects

### [MAMIR](https://github.com/nmrcs/mamir) — Multi-Domain Risk Engine

Inspired by BlackRock's Aladdin, MAMIR (Multi-domain Analytics & Modeling for Incident Risk) provides a single computational core for risk scoring, portfolio loss estimation, backtesting, and stress testing. New domains are defined through configuration without changes to the core.

- **450K mortgages, 26.5M loan-month observations** — walk-forward backtesting with point-in-time features and probability calibration.
- **$29.83B historical portfolio exposure** — expected loss, stress testing, and Monte Carlo simulation with 50K paths using the Vasicek model.
- Detected calibration deterioration one year before ROC-AUC declined.
- **32 ms p50 / 43 ms p95** scoring latency, with zero discrepancies across 3,200 online/offline feature comparisons.
- Validated the same core on mortgage credit risk and synthetic payment fraud, using the latter as a control for data leakage.

`Python` `TypeScript` `Machine Learning` `Gradient Boosting` `Monte Carlo` `Vasicek Model` `Feature Engineering` `Model Calibration` `scikit-learn` `SciPy` `Pandas` `PostgreSQL`

### [OpenMycel](https://openmycel.app) — On-Device AI Assistant

An offline iPhone assistant with local LLM inference, multilingual skill retrieval, and no cloud dependency.

- **2.6s median response time on CPU** with KV-cache reuse.
- **90% task correctness** across 142 benchmark requests in 10 languages.
- Native inference with Metal acceleration and quantized models.

Open-source components:

- [expo-llama](https://github.com/openmycel/expo-llama) — native LLM inference for Expo.
- [expo-rich-text](https://github.com/openmycel/expo-rich-text) — native Markdown editor.
- [Qwen3 Embedding GGUF](https://huggingface.co/openmycel/Qwen3-Embedding-0.6B-GGUF) — quantized multilingual embedding model.

`Swift` `TypeScript` `llama.cpp` `Metal` `KV Cache` `LLM Inference` `Embeddings` `Model Quantization` `GGUF` `React Native` `Expo`

### [EstateScore](https://estatescore.org) — Real Estate Analytics

A Dubai property analytics platform that uses actual market transactions rather than asking prices.

- **173K property sales and 795K rental contracts** from official data.
- Quantitative neighborhood scoring with separate models for three investment strategies.

`Data Engineering` `Data Analytics` `Quantitative Scoring`

## Other Projects

- [support-agent](https://github.com/nmrcs/support-agent) — AI customer support with an evaluation harness for tool execution, reliability, latency, and token consumption.
- [cart-agent](https://github.com/nmrcs/cart-agent) — AI commerce with deterministic pricing, product selection, and budget constraints.
- [stripe-payments](https://github.com/nmrcs/stripe-payments) — Payment idempotency, webhook deduplication, event ordering, and reconciliation.

## Writing

- [Technical articles on my personal website](https://mrcs.page) — English.
- [Engineering articles on Habr](https://habr.com/ru/users/nmrcs/) — Russian, 217K+ views.
