# Wine clustering and cultivar classification

[Notebook](wine_clustering.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/wine-clustering/wine_clustering.ipynb) · [Saved results](https://github.com/VladyslavBiblyi/machine-learning/blob/course-archive/HW7/wine_clustering.ipynb) · [All projects](../)

K-means matched the cultivar labels best, while HDBSCAN had the highest silhouette score among its clustered samples. Excluding noise points can change that comparison.

Inspect scaling first. Proline spans a much larger numeric range than hue and can dominate distances. Then compare the cluster assignments with the known cultivar labels.
