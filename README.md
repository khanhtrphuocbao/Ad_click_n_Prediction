# Ad-click prediction with Spark

Predicts whether a user clicks an advertisement from browsing behaviour and demographics. The logistic regression, SVM and k-nearest-neighbours classifiers run on Apache Spark. Course project for IS405 (Big Data).

## Results

From the saved outputs of [`IS405_Project.ipynb`](source%20code/IS405_Project.ipynb), on 256 held-out users:

| Model | Accuracy | Precision | Recall | F1 |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 0.969 | 0.983 | 0.951 | 0.967 |
| k-nearest neighbours | 0.520 | 0.497 | 0.639 | 0.559 |
| SVM | 0.477 | 0.477 | 1.000 | 0.646 |

Only logistic regression works. The SVM predicts "clicked" for every user, so its recall of 1.0 means nothing, and k-NN is close to guessing. Both were written by hand and use unscaled features, where area income is far larger than the other columns. That is the likely cause, but it was not tested.

## Data

[`datasets/advertising.csv`](datasets/advertising.csv) has 1,000 users with time on site, age, area income, daily internet use, ad topic, city, country, gender, timestamp and the click label.

## Run it

Open the notebook in Google Colab, which it was written for, and point the CSV path to `datasets/advertising.csv`.

## Limitations

One small dataset, one random 70/30 split and no cross-validation.
