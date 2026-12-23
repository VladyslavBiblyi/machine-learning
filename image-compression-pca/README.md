# Image compression and recognition with PCA

[Notebook](faces_pca.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/image-compression-pca/faces_pca.ipynb) · [All projects](../)

Logistic regression classified **77 of 80** held-out images correctly after PCA, one fewer than the raw-pixel model. The test set contains two new images of each of the 40 people represented in training.

| Input | Classifier | Correct |
| --- | --- | ---: |
| 4,096 pixels | Logistic regression | 78/80 |
| PCA | Logistic regression | 77/80 |
| PCA | RBF SVC | 75/80 |
| PCA | Soft voting | 73/80 |

## Two PCA fits

- **Image reconstruction** uses all 400 images to illustrate compression. Retaining 95% of variance takes 123 components.
- **Recognition** learns the basis from 320 training images. The same threshold takes 111 components. The voting model calibrates its SVCs within training folds.

The [Olivetti images](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html) download through scikit-learn. These results concern known subjects in this collection.
