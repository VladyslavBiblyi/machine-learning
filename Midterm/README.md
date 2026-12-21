# Air quality regression

[Notebook](air_quality.ipynb) · [Written analysis](air_quality_analysis.ipynb) · [Open in Colab](https://colab.research.google.com/github/VladyslavBiblyi/CSC-349-OL1/blob/main/Midterm/air_quality.ipynb) · [All projects](../)

A missing-value code of −200 slipped into an early version of the target. Rebuilding the target after cleaning brought linear regression RMSE down from about 53 to 0.4694.

Compare Ridge and Lasso after the missing measurements are handled. Stronger Lasso penalties removed more predictors but increased prediction error. The written analysis includes the original cloud environment notes.
