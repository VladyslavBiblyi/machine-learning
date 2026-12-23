# Heart disease classification

[Notebook](heart_disease_classification.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/heart-disease-classification/heart_disease_classification.ipynb) · [All projects](../)

On 61 held-out cases the **tuned SVC missed 3 of 28 positives**. The shallow tree missed 5.

| Model | ROC AUC | Accuracy | Recall | False positives | False negatives |
| --- | ---: | ---: | ---: | ---: | ---: |
| Tuned SVC | 0.950 | 85.2% | 89.3% | 6 | 3 |
| Decision tree | 0.873 | 77.0% | 82.1% | 9 | 5 |

Five-fold cross-validation on 242 training cases selected C = 10 and gamma = 0.01 with mean validation ROC AUC of 0.897. The table uses the refitted model's decision scores for AUC. Each fold learns its own imputation and encoding.

The sample is small and this test split has been examined before. These results are exploratory. Tree importance measures impurity reduction and cannot establish causality.

[UCI Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease) · [Cleveland data snapshot](https://github.com/lanpa/tensorboardX/blob/4787585b119fc86b9fb4f0c7183a1abe88c40f2c/examples/processed.cleveland.data)
