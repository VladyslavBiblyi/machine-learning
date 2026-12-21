# Applied machine learning

**Saint Joseph’s University · CSC 349** · [Portfolio](https://github.com/VladyslavBiblyi/Portfolio)

## [Which customers are likely to leave?](HW3/)

The churn classifier reached **81% accuracy** but missed about **42% of customers who left**. This case study looks at how the choice of metric changes a retention team's decision.

## Explore by question

| Project | Finding from the saved analysis |
| --- | --- |
| [Preparing network event data](HW2/) | Failed logins had the strongest reported correlation with the event label (0.36). |
| [Customer churn](HW3/) | The classifier caught 58% of churners on the 80/20 split, even with 81% overall accuracy. |
| [Heart disease classification](HW4/) | The support vector classifier reached a ROC AUC of 0.964 compared with 0.873 for the decision tree on this test set. |
| [Voting and boosting](HW5/) | Hard voting led on accuracy (73.44% vs. 72.40%). Soft voting led on recall (70% vs. 62%). |
| [Image compression with PCA](HW6/) | 123 components retained 95% of the variance across 4,096 original features. |
| [Clustering wine samples](HW7/) | K-means matched the cultivar labels best, while HDBSCAN had the highest silhouette score among its clustered samples. |
| [Neural network regularization](HW8/) | In the saved run, dropout improved test accuracy from 73.38% to 77.27%. |
| [Air quality regression](Midterm/) | After removing the −200 missing-value code from the target, the linear model reached an RMSE of 0.4694. |

[Python foundations](HW1/) covers pandas, plotting and first models. The original assignment paths are preserved for course links. Each project above opens with a short guide to the code and interpretation.

## Reading the results

Open the notebooks directly on GitHub to see saved outputs. The Colab links on each project page open the computation in a separate runtime. Data downloads may require network access. Package versions and random initialization can change results. The health datasets are classroom exercises only.
