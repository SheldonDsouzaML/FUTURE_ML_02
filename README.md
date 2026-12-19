# Customer Churn Prediction

A supervised machine-learning project developed during the Future Interns Machine Learning Internship. The objective is to identify customers who may be at risk of churn and explore how predictive signals can support retention planning.

## Problem

Customer churn is a classification problem: use historical customer attributes to estimate whether a customer belongs to the churn class. Model predictions can help prioritise further investigation, but should not be treated as certain outcomes.

## Workflow

1. Inspect and prepare the customer dataset.
2. Handle missing values and encode categorical features.
3. Apply feature scaling where required by the model.
4. Train and compare classification approaches.
5. Evaluate performance using classification metrics.
6. Present the selected model through an application interface.

## Reported model performance

The original project report records the following results for the Random Forest model:

| Metric | Result |
| --- | ---: |
| Accuracy | 79.6% |
| Precision | 73% |
| Recall | 65% |
| F1-score | 69% |

These results are dataset- and split-specific. Accuracy alone is not sufficient to assess a churn model; precision, recall, class balance and the cost of false positives and false negatives should also be considered.

## Technology

- Python
- Pandas and NumPy
- scikit-learn
- Matplotlib and Seaborn
- Streamlit

## Application preview

![Customer churn prediction application](https://github.com/user-attachments/assets/11160ae6-e2d4-42dd-835e-47a3125d823e)

![Customer churn application results](https://github.com/user-attachments/assets/45ad651f-f7dc-40bd-93f8-33b9af079e2e)

## Run locally

```bash
git clone https://github.com/SheldonDsouzaML/FUTURE_ML_02.git
cd FUTURE_ML_02
pip install -r requirements.txt
streamlit run app.py
```

If your local checkout uses a different application entry point, use the filename present in the repository.

## Project context

**Programme:** Future Interns — Machine Learning Internship  
**Project:** Task 2 — Customer Churn Prediction System

---

Educational project. Model outputs should support, not replace, informed business decisions.
