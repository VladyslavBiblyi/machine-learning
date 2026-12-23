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

## Additional experiments

[Ensemble methods](ensembles.ipynb) · [Open in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/diabetes-models/ensembles.ipynb)

On the same split, soft voting identified 61.1% of positive cases and hard voting identified 53.7%. The forest here uses 500 trees, compared with 300 in the main benchmark.

[Neural network regularization](regularization.ipynb) · [Open in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/diabetes-models/regularization.ipynb)

The TensorFlow experiment reserves 123 validation rows before fitting preprocessing on 491 rows. The same 154 test cases remain separate. The saved output verifies the split only. Run the training cells to generate the four-model comparison. For local use, install TensorFlow in the notebook environment with `python -m pip install "tensorflow>=2.20,<3"`.
