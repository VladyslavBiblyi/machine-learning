# Applied machine learning

[Portfolio](https://github.com/VladyslavBiblyi/Portfolio) · [Counter-Strike analysis](https://github.com/VladyslavBiblyi/Portfolio/tree/main/counter-strike/) · [Music classification](https://github.com/VladyslavBiblyi/Portfolio/tree/main/viral-songs/)

## [Customer churn prediction](customer-churn/)

The model achieved 81% accuracy, yet it missed 42% of customers who left. The [case study](customer-churn/) compares three train/test splits and explains why recall matters when choosing whom to contact.

![Among 373 churners, 58% were identified and 42% missed](customer-churn/recall.svg)

## Explore the models

| Project | What stood out |
| --- | --- |
| [Air quality](air-quality/) | A missing-value code in the target distorted the regression error. After cleaning, RMSE was 0.4694. |
| [Image compression](image-compression-pca/) | PCA retained 95% of variance using 123 of 4,096 dimensions. |
| [Wine clustering](wine-clustering/) | The strongest cluster separation and the closest match to cultivar labels came from different methods. |
| [Network events](network-event-preprocessing/) | Failed logins showed the strongest reported correlation with the event label, at 0.36. |
| [Heart disease classification](heart-disease-classification/) | The support vector classifier reached 0.964 ROC AUC and the decision tree reached 0.873. |
| [Diabetes ensembles](diabetes-ensembles/) | Hard voting led on accuracy. Soft voting caught more positive cases. |
| [Neural network regularization](neural-network-regularization/) | Dropout improved test accuracy from 73.38% to 77.27% in the saved run. |

Each project links to a runnable notebook and the original output. Run the cells in order in Colab. Some datasets require internet access. The health examples are educational.

These projects originated in CSC 349 at Saint Joseph’s University. [Original notebooks, written analyses and Python foundations](https://github.com/VladyslavBiblyi/machine-learning/tree/course-archive) are preserved in the archive.
