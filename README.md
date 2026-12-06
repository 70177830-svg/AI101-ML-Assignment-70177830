# AI101-ML-Assignment-70177830

## Dataset Links: 
- A2: (https://doi.org/10.24432/C5PK67)
- B1:(https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)
- C2:(https://huggingface.co/datasets/EdinburghNLP/xsum)

## Task performs notebook and report links:
- A2 Notebook: (https://github.com/70177830-svg/AI101-ML-Assignment-70177830/blob/main/A2_Concrete_Strength/A2_Concrete_Strength.ipynb)
- A2 Report: (https://github.com/70177830-svg/AI101-ML-Assignment-70177830/blob/main/A2_Concrete_Strength/report/A2_Concrete_Report.pdf)
- B1: Notebook: (https://github.com/70177830-svg/AI101-ML-Assignment-70177830/tree/main/Fake_Job_Postings/B1_notebook)
- B1 Report: (https://github.com/70177830-svg/AI101-ML-Assignment-70177830/blob/main/Fake_Job_Postings/report/B1_report.pdf)
- C2 Notebook: (https://github.com/70177830-svg/AI101-ML-Assignment-70177830/blob/main/C2_news_summerisation/C2_notebook%20(1).ipynb)
- C2 Report: (https://github.com/70177830-svg/AI101-ML-Assignment-70177830/blob/main/C2)


## Task A2: Predicting Concrete Compressive Strength
Name: Eman Roll No: 70177830 Section: A Course: AI-101 Introduction to Artificial Intelligence, The University of Lahore Instructor: Dr. Muhammad Awais

## Project Summary
This project predicts the compressive strength of concrete (in MPa) from its mix ingredients and age. It is a regression task. Three models are compared: Linear Regression, Polynomial Ridge and Random Forest.

## Dataset
Concrete Compressive Strength dataset by I-C. Yeh, UCI Machine Learning Repository (CC BY 4.0)
1030 samples, 8 input features, 1 target (Strength in MPa)
No missing values
Two features were added: Water_Cement_Ratio and Log_Age
## Link: https://doi.org/10.24432/C5PK67
Results (test set, 206 samples)
Model	MAE (MPa)	RMSE (MPa)	R²
Linear Regression (baseline)	7.745	9.797	0.628
Polynomial Ridge	4.292	5.425	0.886
Random Forest	3.684	5.345	0.889
Random Forest gave the best test results.

Files
All files are in the A2_Concrete_Strength folder.

## File	Description
A2_Concrete_Strength.ipynb	Notebook with code and outputs
requirements.txt	Python libraries used
A2_Concrete_Report.pdf	Final 2-page report
A2_Concrete_Report.tex	LaTeX source of the report
fig_*.png (6 files)	Figures used in the report
How to Run
Open A2_Concrete_Strength.ipynb in Google Colab.
Click Runtime → Run all.
To run on your own computer:

pip install -r requirements.txt
AI Use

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
Claude (Anthropic) was used to write the report text from the notebook outputs and to format it in LaTeX. All results in the report come from the notebook.

## Task C2 (BBC News XSum)

Per repository guidelines (files > 50 MB and raw datasets are excluded from Git), the BBC News XSum corpus is not committed directly to this folder. Follow the instructions below to fetch and verify the dataset locally or in Google Colab before running C2_notebook.ipynb.

## Dataset Details

Name: XSum (BBC News Extreme Summarisation)

## Source: Hugging Face Hub — GEM/xsum / EdinburghNLP/xsum

Size: 204,045 raw training pairs (15,000 sampled), 11,332 validation pairs (1,000 sampled), 11,334 test pairs (1,000 sampled) (~333 MB Parquet)

Automatic Download via Python / Google Colab (Recommended)

Install the Hugging Face datasets library:

pip install datasets

Load the XSum splits directly in Python (already included in Cell 2 of C2_notebook.ipynb):

from datasets import load_dataset ds = load_dataset("GEM/xsum")
