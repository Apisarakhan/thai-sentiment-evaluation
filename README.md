# Thai Social Media Sentiment Evaluation

Evaluation notebook comparing **`ZombitX64/MultiSent-E5-Pro`** (Hugging Face Transformers) and **NECTEC AI for Thai (`S-Sense`)** against 381 manually labeled Thai social media comments (`positive`, `neutral`, `negative`).

## Summary (381 Comments)

| Comparison | Accuracy | Macro-F1 | Weighted-F1 |
| :--- | :---: | :---: | :---: |
| MultiSent-E5-Pro vs. Initial Human Labels | 74.02% (282/381) | 0.6397 | 0.7503 |
| AI for Thai (S-Sense) vs. Initial Human Labels | 69.29% (264/381) | 0.6228 | 0.7037 |
| After reconciling 39 consensus mismatches | 84.25% (321/381) | 0.7686 | 0.8475 |

Of the 99 comments where the human label and `MultiSent-E5-Pro` disagreed:
- 43 matched the human label under AI for Thai
- 39 matched `MultiSent-E5-Pro` under AI for Thai
- 17 differed across all three (mostly sarcasm, slang, or mixed-tone comments)

## Usage

Open `thai_sentiment_evaluation.ipynb` in Google Colab or Jupyter and replace `YOUR_AIFORTHAI_API_KEY` in Cell 14 with your own [AI for Thai](https://aiforthai.in.th/) API key.
