<h1 align="center">🔎 SpecSense</h1>

<p align="center">
  <strong>AI-Powered Tech Device Recommender &amp; Specification Evaluator</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-Web_UI-FF4B4B?logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/Google_Gemini-LLM_Ranking-4285F4?logo=google&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
</p>

---

## 🎯 Overview

SpecSense is a Python + Streamlit recommendation tool that evaluates tech devices available in the Indian market—**Smartphones, Tablets, TWS Earbuds, TVs, and Smartwatches**—against weighted user priorities (camera, battery, display, performance, ANC, gaming) and budget sliders, returning structured fit/regret scores and summarized feedback via Google Gemini.

## ⚡ Pipeline Flow

```text
[Streamlit Controls] ──> Device Category + 1–5 Feature Sliders + INR Budget
                                    │
                                    ▼
[Structured Prompt] ───> Google Gemini API (`generateContent`) ──> JSON Ranking
                                    │
                                    ▼
[Parsed Results UI] ───> Price, Feature Scores, Fit/Regret % & Review Summaries
```

## ✨ Features

- **5 Device Categories:** Supports `Mobile`, `Tablet`, `TWS`, `TV`, and `Smart-Watch` with category-specific feature weights.
- **Weighted Preference Sliders:** Rate priorities `1–5` (e.g., Camera, Battery Life, Sound Quality, Gaming Performance) alongside category INR budget bounds.
- **Fit & Regret Scoring:** Requests structured JSON scoring (`fit_rating`, `regret_rating`, per-feature scores, summary) paired with forum review summaries.
- **Environment-Managed Secrets:** Loads `GEMINI_API_KEY` via `python-dotenv` without hardcoding credentials.

## 🚀 Getting Started

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Set your API key in `.env`:**
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
3. **Run the Streamlit app:**
   ```bash
   streamlit run app.py
   ```

## 📂 Project Structure

```text
SpecSense/
├── app.py                # Streamlit UI, Gemini API prompt & JSON recommendation parser
├── requirements.txt      # streamlit, python-dotenv, requests
├── .devcontainer/        # Dev Container configuration
└── LICENSE               # MIT License
```

## 📄 License

See [LICENSE](LICENSE) for details.
