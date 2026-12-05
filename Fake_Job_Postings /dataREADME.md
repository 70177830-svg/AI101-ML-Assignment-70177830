# Task B1: Fake Job Postings Detection

**Student:** Eman Khalid | **Roll No:** 70177830 | **Section:** A  
**Course:** AI-101 Introduction to Artificial Intelligence (Department of Intelligent Systems, The University of Lahore)  
**Instructor:** Dr. Muhammad Awais, AI Architect  
**Repository:** https://github.com/70177830-svg/AI101-ML-Assignment-70177830

## Dataset & Setup
- **Dataset:** Employment Scam Aegean Dataset (EMSCAD) — `17,880` raw job postings (`17,014` legitimate / `866` fraudulent, `4.84%` fraud prevalence) across `18` attributes.
- **Split & Reproducibility:** Stratified `75% / 10% / 15%` split (`2,682` held-out test postings: `2,552` legitimate, `130` fraudulent) with `SEED = 70177830`.
- **Features:** Word TF-IDF (`1--2` n-grams, up to `12,000` features), character TF-IDF (`char_wb`, `3--5` n-grams, up to `8,000` features), and `13` structural/stylistic metadata features (`MinMaxScaler` fit on training split only).

## Held-Out Test Results (15% Split, $N = 2,682$)
| Model | Threshold ($\tau^*$) | Precision | Recall | F1 | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| ComplementNB | `0.9930` | `0.7281` | `0.6385` | `0.6803` | `0.9538` | `0.7518` |
| **Calibrated LinearSVC** | `0.3701` | `0.8810` | **`0.8538`** | **`0.8672`** | `0.9893` | **`0.9249`** |
| Balanced LogReg | `0.7577` | `0.8720` | `0.8385` | `0.8549` | **`0.9894`** | `0.9134` |
| Hybrid Voting Ensemble | `0.6310` | **`0.8926`** | `0.8308` | `0.8606` | `0.9850` | `0.9068` |

- **Best Model (`Calibrated_LinearSVC`):** Test F1 `0.8672`, PR-AUC `0.9249`, ROC-AUC `0.9893`, accuracy `98.73%`, confusion matrix `[[2537, 15], [19, 111]]`.
- **Ablation (`Balanced_LogReg`):** Text-Only TF-IDF F1 `0.8434` vs. Hybrid Text + Structural Metadata F1 `0.8549` (`+0.0115`).

## Key Figures & Files
- `pr_roc_curves.png` — Test Precision-Recall and ROC curves across all four models.
- `confusion_ablation.png` — `Calibrated_LinearSVC` confusion matrix and Text-Only vs. Hybrid Metadata ablation.
- `main.tex` / compiled report PDF — Two-column IEEE-style report for Task B1.
