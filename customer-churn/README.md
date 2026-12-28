# Customer churn prediction

[Notebook](churn_classification.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/customer-churn/churn_classification.ipynb) · [All projects](../)

The model flagged newer customers on month-to-month contracts as more likely to leave, so I’d prioritize them for retention calls.

Of the 100 customers the model ranked most likely to leave, **80 actually left**. A random selection of 100 would average 26.5 departures. That’s about **3 times as many** potential departures identified with the same number of calls.

## Model performance

**215 of 373 customers who left were identified** on the primary test split. A model that always predicts “stay” would reach 73.5% accuracy here and miss every departure.

![The classifier identified 58% and missed 42% of churners](recall.svg)

The ranking covers 1,409 test customers. A controlled trial would show whether calling high-risk customers improves retention.

## Split sensitivity

| Train / test | Accuracy | Precision | Recall | F1 | ROC AUC |
| --- | ---: | ---: | ---: | ---: | ---: |
| 80 / 20 | 81.1% | 66.4% | 57.6% | 0.617 | 0.856 |
| 70 / 30 | 78.4% | 73.6% | 32.1% | 0.447 | 0.850 |
| 60 / 40 | 79.7% | 59.8% | 72.2% | 0.654 | 0.859 |

The three splits overlap. Five-fold validation on the primary training set also showed more variation in recall than in ranking performance. Before deploying a fixed cutoff, a team would need to check its stability against new data.

## Method

The [IBM Telco dataset](https://github.com/IBM-Labs/telco-customer-churn-on-icp4d/blob/d5371f5d83a446ad5673cbcca3b814b926491f8a/data/Telco-Customer-Churn.csv) contains 7,043 records. Converting total charges to numbers exposes 11 blanks. Each fit excludes customer ID and learns imputation, scaling and category encoding on its training rows. The logistic classifier uses stochastic gradient descent. The ROC curve, confusion matrix and coefficient table all use the 80/20 model.
