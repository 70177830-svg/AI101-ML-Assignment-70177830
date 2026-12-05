# Task C2: Text Summarization on BBC News & XSum

**Student:** Eman Khalid | **Roll No:** 70177830 | **Section:** A  
**Course:** AI-101 Introduction to Artificial Intelligence (Department of Intelligent Systems, The University of Lahore)  
**Instructor:** Dr. Muhammad Awais, AI Architect  
**Repository:** https://github.com/70177830-svg/AI101-ML-Assignment-70177830

## Dataset & Setup
- **Dataset:** BBC News Summary (`bbc_news_data.csv`) — `2,225` raw rows cleaned to `2,127` deduplicated article-summary pairs (`98` duplicates removed), contextualized alongside BBC-style single-document summarization benchmarks such as XSum.
- **Length & Compression:** Articles average `384.11` words (median `331.0`, std `241.40`); reference summaries average `165.35` words (median `142.0`, std `110.30`), with a mean compression ratio of `0.4305` (`43.05%`).
- **Split & Reproducibility:** `70% / 15% / 15%` split (`1,488` train, `319` validation, `320` test) with `SEED = 70177830` and a `142`-word target summary budget taken from the training median.

## Held-Out Test Results ($N = 320$)
| Model | Unigram F1 | Bigram F1 | TF-IDF Cosine | Avg. Words |
| :--- | :---: | :---: | :---: | :---: |
| Lead-Sentences Baseline | `0.6106` | `0.4988` | `0.6027` | `154.0` |
| **TF-IDF Centroid Extractive** | **`0.7251`** | **`0.6661`** | **`0.7606`** | `153.1` |

- **Key Finding:** `TF-IDF Centroid Extractive` beats the `Lead-Sentences Baseline` across every test metric (`+0.1145` Unigram F1, `+0.1673` Bigram F1, `+0.1579` TF-IDF Cosine) at nearly identical summary lengths (`153.1` vs. `154.0` words).

## Key Figures & Files
- `c2_length_compression.png` — Article vs. reference summary length histograms and compression ratio distribution.
- `c2_model_comparison.png` — Test comparison of Lead-Sentences Baseline vs. TF-IDF Centroid Extractive.
- `main.tex` / compiled report PDF — Two-column IEEE-style report for Task C2.
