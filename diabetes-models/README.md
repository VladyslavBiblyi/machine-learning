# Diabetes classification

[Compare five models](comparison.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/diabetes-models/comparison.ipynb) · [Data](diabetes.csv) · [All projects](../)

**AdaBoost identified 31 of 54 positives.** The neural network identified only 7, even though their ROC AUC scores were close. The ranking of cases and the decision to flag them tell different stories.

| Model | Accuracy | Recall | F1 | ROC AUC |
| --- | ---: | ---: | ---: | ---: |
| Majority | 64.9% | 0% | 0.000 | 0.500 |
| Logistic regression | 70.8% | 50.0% | 0.545 | 0.813 |
| Random forest | 74.0% | 53.7% | 0.592 | 0.816 |
| AdaBoost | 74.7% | 57.4% | 0.614 | 0.818 |
| Neural network | 68.8% | 13.0% | 0.226 | 0.814 |

All models use the same stratified split of the [Pima diabetes data](https://www.kaggle.com/datasets/mragpavank/diabetes). The pipelines learn median replacements and scaling from 614 training rows and evaluate 154 held-out rows. This single split is an educational example. It cannot establish clinical performance.

## Reproduce the comparison

Open the comparison notebook beside the CSV and run the cells in order with pandas, NumPy, Matplotlib and scikit-learn (tested with 1.8). Colab can fetch the CSV from this repository.

## Earlier experiments

The [voting and boosting notebook](ensembles.ipynb) and [TensorFlow regularization notebook](regularization.ipynb) use different splits and preprocessing. Compare variants within each experiment only. Both use KaggleHub.
