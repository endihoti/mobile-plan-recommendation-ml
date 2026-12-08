# Megaline Plan Recommendation — My First Machine Learning Model

A classification model that recommends the right phone plan (**Smart** or **Ultra**) based on a customer's monthly usage: calls, minutes, messages and data.

## What I did
- Split 3,214 records into **training (60%), validation (20%) and test (20%)** sets
- Trained and tuned three models:
  - **Decision Tree**: tested `max_depth` 1–10
  - **Random Forest**: tested `n_estimators` 10–50 and `max_depth` 1–10
  - **Logistic Regression**: linear baseline
- Picked the best model on the validation set, then evaluated it once on the test set
- Ran a sanity check against a dummy model that always predicts the most common plan

## Results
| Model | Validation accuracy |
|---|---|
| Logistic Regression | 0.7185 |
| Decision Tree (max_depth = 8) | 0.8025 |
| **Random Forest (n_estimators = 40, max_depth = 9)** | **0.8212** |

- **Test accuracy: 0.8087**, above the project target of 0.75
- Dummy baseline: 0.6936, so the model is about 11 percentage points better than guessing

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
The notebook expects the data at `../datasets/users_behavior.csv`. The data belongs to TripleTen, so it isn't included here.

## Tools
Python, pandas, scikit-learn, Jupyter Notebook

## Files
- `requirements.txt`: Python packages needed
- `notebook.ipynb`: the full workflow

---
*Completed as part of the TripleTen bootcamp. The dataset was provided by TripleTen and is not included in this repository.*
