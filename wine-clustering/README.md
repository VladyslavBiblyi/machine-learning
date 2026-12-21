# Wine clustering and cultivar classification

[Notebook](wine_clustering.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/wine-clustering/wine_clustering.ipynb) · [Earlier exploration before the split correction](https://github.com/VladyslavBiblyi/machine-learning/blob/course-archive/HW7/wine_clustering.ipynb) · [All projects](../)

K-means with a training-derived cultivar label and logistic regression each classified **35 of 36** held-out wines correctly. Predicting the most common cultivar got 14 right. With a test set this small, one error shifts accuracy by 2.8 percentage points.

The notebook splits the data before fitting the scaler, clusters or label mapping. The separate clustering analysis uses only the 142 training wines. DBSCAN scored highest on silhouette (0.348) but assigned only 47.9% of samples to clusters. K-means covered all wines and matched cultivar labels most closely.

Run the notebook in order with Python, pandas, NumPy, Matplotlib and scikit-learn 1.3 or later. The wine data ships with scikit-learn.
