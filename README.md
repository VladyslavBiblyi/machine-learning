# Applied machine learning

[Portfolio](https://github.com/VladyslavBiblyi/Portfolio) · [Customer churn](customer-churn/) · [Run locally](#run-locally)

## [Customer churn prediction](customer-churn/)

The model flagged newer customers on month-to-month contracts as more likely to leave, so I’d prioritize them for retention calls.

Of the 100 customers the model ranked most likely to leave, **80 actually left**. A random selection of 100 would average 26.5 departures. That’s about **3 times as many** potential departures identified with the same number of calls.

Across the full test set, the model identified **215 of 373** customers who left. It missed 158 despite reaching 81% accuracy.

![Among 373 customers who left, 58% were identified and 42% missed](customer-churn/recall.svg)

## All projects

| Project | Result | Method |
| --- | --- | --- |
| [Customer churn](customer-churn/) | 80 of the 100 highest-risk customers left, about 3 times the number expected at random. | Logistic regression and risk ranking |
| [Air quality](air-quality/) | Lasso estimated CO with 0.6293 mg/m³ RMSE on later hours. | Time-series validation |
| [Image compression](image-compression-pca/) | Logistic regression recognized 77 of 80 images with 111 components, versus 78 using all 4,096 pixels. | PCA and classification |
| [Wine clustering](wine-clustering/) | K-means with training-derived labels and logistic regression each classified 35 of 36 wines correctly. | Clustering and held-out evaluation |
| [Network events](network-event-preprocessing/) | Preserving the literal `None` category kept 1,966 records distinct from missing values. | Categorical encoding |
| [Heart disease](heart-disease-classification/) | A tuned SVC scored 0.950 ROC AUC and a shallow tree scored 0.873 on 61 cases. | Cross-validation and model interpretation |
| [Diabetes](diabetes-models/) | AdaBoost caught 31 of 54 positives and a neural network caught 7 despite similar ROC AUC scores. | Classification, ensembles and regularization |

## Run locally

Use Python 3.12 in a fresh virtual environment. From the repository root, run

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open a project notebook and run its cells from the top. The individual project pages also link to Colab. The air, churn, heart and face datasets download on first use. The network and diabetes CSVs are included. Only the optional TensorFlow experiment needs an additional installation, described in [Diabetes](diabetes-models/).

The saved results use the package versions in [requirements.txt](requirements.txt). The health projects are educational. This collection grew out of work at Saint Joseph’s University.
