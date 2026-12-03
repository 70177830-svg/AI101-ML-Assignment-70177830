# AI101 ML Assignment - Task A2: Predicting Concrete Compressive Strength

**Name:** Eman
**Roll No:** 70177830
**Section:** A
**Course:** AI-101 Introduction to Artificial Intelligence, The University of Lahore
**Instructor:** Dr. Muhammad Awais

## Project Summary
This project predicts the compressive strength of concrete (in MPa) from its mix
ingredients and age. It is a regression task. Three models are compared:
Linear Regression, Polynomial Ridge and Random Forest.

## Dataset
- Concrete Compressive Strength dataset by I-C. Yeh, UCI Machine Learning Repository (CC BY 4.0)
- 1030 samples, 8 input features, 1 target (Strength in MPa)
- No missing values
- Two features were added: `Water_Cement_Ratio` and `Log_Age`
- Link: https://doi.org/10.24432/C5PK67

## Results (test set, 206 samples)

| Model | MAE (MPa) | RMSE (MPa) | R² |
|---|---|---|---|
| Linear Regression (baseline) | 7.745 | 9.797 | 0.628 |
| Polynomial Ridge | 4.292 | 5.425 | 0.886 |
| Random Forest | 3.684 | 5.345 | 0.889 |

Random Forest gave the best test results.

## Files
All files are in the `A2_Concrete_Strength` folder.

| File | Description |
|---|---|
| `A2_Concrete_Strength.ipynb` | Notebook with code and outputs |
| `requirements.txt` | Python libraries used |
| `A2_Concrete_Report.pdf` | Final 2-page report |
| `A2_Concrete_Report.tex` | LaTeX source of the report |
| `fig_*.png` (6 files) | Figures used in the report |

## How to Run
1. Open `A2_Concrete_Strength.ipynb` in Google Colab.
2. Click **Runtime → Run all**.

To run on your own computer:
```
pip install -r requirements.txt
```

## AI Use
Claude (Anthropic) was used to write the report text from the notebook outputs and
to format it in LaTeX. All results in the report come from the notebook.
