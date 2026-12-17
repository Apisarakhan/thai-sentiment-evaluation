# 💬 Thai Social Media Sentiment Analysis — Human-in-the-Loop NLP Evaluation

An NLP evaluation and disagreement-adjudication pipeline built during my Teaching Assistant / Research Assistant work at Kasetsart University, Sriracha Campus. Evaluates **`ZombitX64/MultiSent-E5-Pro`** (Hugging Face Transformers) against **381 manually labeled Thai social media comments** (`positive` / `neutral` / `negative`) and uses the **NECTEC AI for Thai (`S-Sense`) API** as an independent second-opinion adjudicator to resolve ambiguous cases.

## 📊 Evaluation Results (381 Thai Comments)

| Evaluation Stage | Accuracy | Macro-F1 | Weighted-F1 |
| :--- | :---: | :---: | :---: |
| **`MultiSent-E5-Pro` vs. Initial Human Labels** | 74.02% (`282/381`) | 0.6397 | 0.7503 |
| **`AI for Thai (S-Sense)` vs. Initial Human Labels** | 69.29% (`264/381`) | 0.6228 | 0.7037 |
| **Post-Adjudication Consensus (39 cases reconciled)** 🏆 | **84.25%** (`321/381`) | **0.7686** | **0.8475** |

### Disagreement Analysis (99 Mismatched Comments)
- **43 cases:** `AI for Thai` agreed with the human annotator
- **39 cases:** `AI for Thai` agreed with `MultiSent-E5-Pro` (reconciled in consensus pass)
- **17 cases:** All three disagreed (sarcasm, slang, mixed-tone Thai comments)

## ✨ Pipeline Highlights
- **Long-Text Chunking:** Splits long Thai comments cleanly (`chunk_text`) before Transformer inference.
- **Dual-Model Benchmarking:** Compares open-source Transformer (`MultiSent-E5-Pro`) with NECTEC's Thai-native `S-Sense` REST API.
- **Consensus Label Refinement:** Exports reconciled annotations (`sentiment` vs. `sentiment_new`) for dataset quality improvement.

## 🛠️ Tech Stack
- **NLP / ML:** Python · Hugging Face `transformers` · PyTorch · Scikit-learn
- **APIs & Data:** AI for Thai (`S-Sense`) REST API · `requests` · Pandas

## 🚀 Running the Notebook
1. Open [`thai_sentiment_evaluation.ipynb`](thai_sentiment_evaluation.ipynb) in Google Colab or Jupyter.
2. Replace `YOUR_AIFORTHAI_API_KEY` in Cell 14 with your own [AI for Thai](https://aiforthai.in.th/) API key *(the original key has been safely redacted before publishing)*.

---
Developed by **Apisara Khantaram** — B.S. Computer Science, Kasetsart University Sriracha Campus
