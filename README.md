# Predicting Employee Attrition

**Predicted which employees are likely to leave, and why, with a random forest model.**

Team project for STAT 208 (team "Breaking Bias").

---

## Questions

1. Which employees are likely to leave?
2. Which factors matter most?
3. What should HR do about it?

## Data

Employee records with demographics, job details, pay, tenure, work-life balance and remote-work status, plus whether each employee stayed or left (`PredictionData.csv`).

## Approach

- **Exploratory analysis** of attrition by age, department, job level, work-life balance and income.
- **Random forest classifier** trained on an 80/20 train/validation split.
- **Feature importance** to rank the drivers of attrition.
- **Segment breakdowns** by department and age group for targeted retention plans.

## Results

| Metric | Value |
|---|---|
| Accuracy | 74.6% |
| Balanced accuracy | 74.5% |
| Kappa | 0.49 |
| Sensitivity (stayed) | 76.1% |
| Specificity (left) | 72.9% |

**Top drivers of attrition:** remote work, education level, work-life balance, years at company, age, company tenure, monthly income, distance from home, marital status and job level.

**Where attrition is highest:** employees aged 20 to 29, and the Finance and Technology departments.

## Files

| File | What it is |
|---|---|
| `STAT208 Attrition Report BreakingBias.docx` | Final report: analysis, model, results and recommendations |
| `Project Proposal (Breaking Bias).docx` | Project proposal |
| `PredictionData.csv` | Dataset |

## Skills

Classification · Random forest · Feature importance · Model evaluation (accuracy, kappa, sensitivity, specificity) · HR analytics
