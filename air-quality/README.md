# Air quality modeling

[Notebook](air_quality.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/air-quality/air_quality.ipynb) · [Saved results](https://github.com/VladyslavBiblyi/machine-learning/blob/course-archive/Midterm/air_quality.ipynb) · [All projects](../)

A missing-value code of −200 slipped into an early version of the target. Rebuilding the target after cleaning brought linear regression RMSE down from about 53 to 0.4694.

Compare Ridge and Lasso after the missing measurements are handled. Stronger Lasso penalties removed more predictors but increased prediction error.
