# Predicting hotel booking cancelling based on real life data
### Authors: Markus Kaljumäe, Mattias Reimand, Tormi Tartes
---

## Motivation and goal

Cancellations cost hotels revenue (37% of bookings in our data are cancelled). Our goal is to find the probability that a booking will be canceled, based on collected data. A hotel could use this to plan occupancy more reliably.


## Data

The data comes from [Kaggle](https://www.kaggle.com/datasets/mathsian/hotel-bookings?select=hotel_bookings.csv) and the used table is (`hotel_bookings.csv`). It contains 119,390 bookings from two hotels in Portugal (a city hotel and a resort hotel) between July 2015 and August 2017. It comes from the article by Antonio, de Almeida and Nunes (2019), *Hotel booking demand datasets*, Data in Brief.

## Contents of the repository

| File / folder | What it contains |
|---|---|
| `README.md` | Current file |
| `notebook.ipynb` | The whole analysis: data exploration, removing leaking columns, train/validation/test split, models and evaluation, results |
| `data/hotel_bookings.csv` | The dataset |
| `data/article.html`, `data/kaggle.html` | The article and the Kaggle page the data comes from |

The notebook goes through the following parts in order:
1. Exploratory data analysis
2. Feature selection (columns that are only known after the booking are removed)
3. Time-based split (train: Jul 2015 – Dec 2016, validation: Jan – Apr 2017, test: May – Aug 2017)
4. Models: baseline, logistic regression, random forest, gradient boosting
5. Tuning and threshold selection (validation set)
6. Feature importance
7. Final evaluation on the test set, comparison of all models
8. Conclusions

## Results

We compared a baseline (always predicts the overall cancellation rate) with logistic regression, random forest and gradient boosting. Gradient boosting (`HistGradientBoostingClassifier`) worked best and was evaluated on the test set:

| | ROC AUC | F1 | Accuracy |
|---|---|---|---|
| Baseline | 0.50 | 0.00 | 0.59 |
| Gradient boosting | 0.83 | 0.70 | 0.75 |

The model predicts cancellations much better than the baseline, but it works less well on summer 2017 than on earlier months, because cancellations at the resort hotel rose during that period. We also tested logistic regression and random forest for comparison. On the test set all three models performed similarly (ROC AUC 0.82–0.83).

## How to replicate our research

1. Clone the repository
   ```bash
   git clone https://github.com/kaljumae/ids-hotel.git
   cd ids-hotel
   ```

2. Install Python 3.10+ and the required packages
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
   (If you use Anaconda, all of these are already installed.)

   
3. The data is already in the `data/` folder. If it is missing, download `hotel_bookings.csv` from [Kaggle](https://www.kaggle.com/datasets/mathsian/hotel-bookings?select=hotel_bookings.csv) and put it there.

4. Open the notebook and run all cells
   ```bash
   jupyter notebook notebook.ipynb
   ```
   Then choose **Kernel → Restart & Run All**.

All models use `random_state=1`, so the results are identical on every run.