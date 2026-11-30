# Attention-Based News Classifier

Comparison of an LSTM, an LSTM with attention, and a small Transformer
for news topic classification in Keras, trained on a 30,000-article
subset of AG News (World, Sports, Business, Sci/Tech) and tested
cross-source on BBC News without retraining.

## Results

| Model | AG News test acc. | BBC News (cross-source) |
|---|---|---|
| LSTM | 88.98% | 89.8% |
| LSTM + Attention | 89.18% | 92.6% |
| Transformer | 87.98% | 71.6% |
| Averaged word vectors (baseline) | ~90.8% | - |

## Key Findings
- A simple averaged-word-vector baseline beat all three deep models on AG News.
- The Transformer dropped to 71.6% on BBC, labelling many business articles as World.
- Business and Sci/Tech were the most confused classes.
- BBC articles are much longer than AG News articles and are truncated at 60 tokens, so part of the drop is domain shift.
- Single seed and 500 BBC articles: results are indicative, not conclusive.

## Tech Stack
Python, TensorFlow/Keras, Pandas, NumPy, scikit-learn

## How to Run
1. Open `news_classification_comparison.ipynb` in Google Colab or Jupyter
2. Install dependencies
3. Run all cells




## Run in Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zohaibmahar234/attention-based-news-classifier/blob/main/news_classification_comparison.ipynb)
