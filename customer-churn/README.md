# Customer churn prediction

[Notebook](churn_classification.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/customer-churn/churn_classification.ipynb) · [Saved results](https://github.com/VladyslavBiblyi/machine-learning/blob/course-archive/HW3/churn_classification.ipynb) · [All projects](../)

The classifier caught 58% of churners on the 80/20 split, even with 81% overall accuracy.

## What would a retention team see?

The 80/20 test set contained 1,409 customers. Of those, 373 left. Predicting that everyone stayed would already give **73.5% accuracy**. The more useful question is how many departing customers a team can reach within its contact budget.

![In the 80/20 evaluation the model identified 58% of actual churners and missed 42%](recall.svg)

| Train / test | Accuracy | Churn precision | Churn recall | Churn F1 |
| --- | ---: | ---: | ---: | ---: |
| 80 / 20 | 81% | 66% | 58% | 0.62 |
| 70 / 30 | 78% | 74% | 32% | 0.45 |
| 60 / 40 | 80% | 60% | 72% | 0.65 |

The splits change both the training and evaluation samples. The recall differences make a good case for repeated stratified validation before choosing a model.

## From raw data to predictions

1. Load [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) through KaggleHub. Converting total charges to numbers reveals 11 missing values hidden as whitespace.
2. Drop the customer ID. Fit median imputation and scaling for numbers, plus most-frequent imputation and one-hot encoding for categories, inside a scikit-learn pipeline.
3. Fit a logistic classifier with stochastic gradient descent. Inspect the confusion matrices, ROC curves and coefficients. The coefficient table at the end belongs to the last fit (60/40).

## Next decision

If the team can call only 100 people per week, rank customers by estimated churn risk and measure how many of those 100 actually leave. A randomized retention pilot would then test whether making the call changes that outcome.

## Run locally

With Python 3.11, open a terminal in this folder and run:

```bash
python -m pip install -r requirements.txt
jupyter lab churn_classification.ipynb
```

Run all cells in order. The table above reports the original notebook outputs.
