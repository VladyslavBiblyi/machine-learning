# Air quality modeling

[Notebook](air_quality.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/air-quality/air_quality.ipynb) · [All projects](../)

The sensor models estimate carbon monoxide **at the time of measurement**. Lasso had the lowest observed RMSE on the later hours, narrowly ahead of Ridge and ordinary linear regression.

| Model | RMSE (mg/m³) | MAE (mg/m³) |
| --- | ---: | ---: |
| Training mean | 1.3576 | 1.0831 |
| Linear regression | 0.6345 | 0.3965 |
| Ridge | 0.6344 | 0.3974 |
| Lasso | 0.6293 | 0.3860 |

## Evaluation

Of 9,357 hourly rows, 1,683 lacked a CO reference value. I treated −200 as missing before constructing targets, used the first 6,139 labeled hours for training and reserved the last 1,535 for testing. Four expanding validation windows set the regularization strengths. The predictors include sensor readings, weather and hour of day.

The earlier random split included other reference measurements and gave linear regression an RMSE of 0.4694. The new estimate reflects a different input set and time period. The separate classification comparison uses the same three CO bins for every classifier.

[UCI Air Quality](https://archive.ics.uci.edu/dataset/360/air+quality) · [CSV snapshot](https://github.com/acesanu/AirQualityUCI/blob/75ac9f64bbcffdf451a5eaab155174d2ffce5ed9/AirQualityUCI.csv)
