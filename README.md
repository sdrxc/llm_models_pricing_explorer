# 📊 LLM Model Pricing & Metadata Explorer

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/pandas-1.5+-navy.svg)](https://pandas.pydata.org/)
[![Gradio](https://img.shields.io/badge/Gradio-UI-orange.svg)](https://gradio.app/)
[![Data Source-LiteLLM](https://img.shields.io/badge/Data%20Source-LiteLLM-green.svg)](https://github.com/BerriAI/litellm)

An analytics pipeline and interactive explorer for live, community-maintained pricing and metadata of over **2,900+ LLM and AI models** across all major providers (OpenAI, Anthropic, Google, AWS Bedrock, Azure, Groq, Mistral, Cohere, etc.). No API key is required.

---

## 🏗️ Architecture & Data Pipeline

The notebook implements a structured pipeline from data retrieval to analysis, visualization, and export:

```mermaid
graph TD
    A[LiteLLM Public Cost Map JSON] -->|Fetch with retries & timeout| B{Live Fetch Success?}
    B -->|Yes| C[Update Local Cache & Meta]
    B -->|No| D[Fallback to Local .cache/]
    C --> E[Flatten JSON to Pandas DataFrame]
    D --> E
    E --> F[Core & Extra Field Extraction]
    F --> G[Calculate Derived Cost Columns]
    G --> H[Explore & Filter Helpers]
    H --> I[Deep Analytics & Visualizations]
    H --> J[Interactive Gradio Cost Calculator]
    H --> K[Export CSV, JSON, Parquet]
```

---

## ✨ Features

### 📡 1. Robust Fetch Layer
- **Resilient Retrieval**: Configurable timeouts and exponential-backoff retries.
- **Schema Validation**: Sanity checks incoming JSON structure (e.g., checking for the `sample_spec` marker) to prevent parsing corrupted metadata.
- **Graceful Cache Fallback**: Saves a local cache in `./.cache/model_prices_and_context_window.json`. If github.com is unreachable, the system transparently loads from the cache so your execution doesn't crash.

### 🧹 2. Tidy Data Normalization
- Flattens the raw nested JSON dictionary structure into a tabular Pandas DataFrame.
- Maps 27+ core attributes (e.g., context window size, max input/output tokens, feature support tags like vision, tool choice, reasoning, function calling, and deprecation dates) while preserving all other provider-specific keys in a catch-all `extra_fields` column.

### 💰 3. Standardized Derived Metrics
- Translates raw per-token costs to USD per **1K tokens** and USD per **1M tokens** for intuitive comparison.
- Computes a **Blended Cost per 1M tokens** based on a standard 3:1 input-to-output token ratio:
  $$\text{Blended Cost} = \frac{3 \times \text{Input Cost} + \text{Output Cost}}{4}$$

### 🔍 4. Search & Filtering Helpers
- `search_models()`: Query specific subsets of models filtered by provider name, mode, cost thresholds, or capabilities (e.g., `supports_vision` or `supports_function_calling`).
- `search_full_table()`: Performs case-insensitive text search across all columns in the model database.

### 📈 5. Exploratory Data Analysis & Plots
Includes professional visual plots generated using `matplotlib` and `seaborn`:
1. **Leaderboard**: Top 15 cheapest chat models by input cost.
2. **Distribution**: Log-scale distributions of context window sizes (max tokens) and input costs.
3. **Provider Analysis**: Model counts across top providers and execution modes.
4. **Correlation**: Relationship scatter plots between context size and input cost (sized and colored by provider/cost).
5. **PCA Clustering**: Principal Component Analysis showing provider groupings based on max tokens, input cost, and output cost.
6. **Frontier Models comparison**: Boxplots comparing cost distributions of frontier models from OpenAI, Anthropic, Google, and Bedrock.
7. **Premium Tier**: Top 15 most expensive models.

### 🖥️ 6. Interactive Cost Calculator (Gradio)
- An in-notebook UI to select a provider and model, specify input/output tokens, and see calculated pricing.
- Fetches real-time exchange rates via a public API (with local fallback values) to estimate costs in **INR, EUR, GBP, USD**, and other global currencies.

### 💾 7. Multi-Format Data Exports
Saves raw and processed datasets with ISO-8601 UTC timestamps into the `output/` directory:
- **CSV**
- **JSON** (tidy array of records)
- **Parquet** (leveraging `pyarrow` for column-store speed and storage efficiency)

---

## 🚀 Getting Started

### 📋 Prerequisites

Install the required dependencies using pip:

```bash
pip install pandas requests tabulate matplotlib seaborn scikit-learn gradio pyarrow
```

### 🏃 Running the Notebook

Open `llm_model_pricing_explorer.ipynb` in your preferred Jupyter environment (VS Code, JupyterLab, etc.) and run the cells sequentially:

```bash
jupyter notebook llm_model_pricing_explorer.ipynb
```

---

## 📌 Notes & Caveats

> [!NOTE]
> Prices reflect LiteLLM's community-maintained cost map, which is the same engine powering the `litellm` SDK internally. There is no true official "live-metered" cross-provider pricing API.

> [!WARNING]
> Pricing data can lag official announcements by hours or days. For billing-critical decisions, always cross-reference against the provider's official pricing page.

> [!TIP]
> Some rows model non-text endpoints (e.g., `image_generation`, `audio_speech`, `embeddings`, `rerank`). These endpoints price on different units (per-image, per-second, per-pixel), so token-based cost fields will naturally display as `NaN`. This is expected behavior.