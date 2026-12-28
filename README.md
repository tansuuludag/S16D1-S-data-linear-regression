# Predicting NBA Win Rating with Linear Regression

How much of a player's win rating can we explain with minutes played, and what is missing?

The data has 4,000 player records from 1977 to 2021. The target is `win_rating` (Wins Above Replacement): the extra wins a player brings compared to a replacement player.

## Results

All scores are averages from 5-fold cross-validation.

| Model | R² | RMSE (wins) |
|---|---|---|
| Minutes played | 0.56 | 2.30 |
| Minutes + `do_ratio` | 0.63 | 2.10 |
| **Minutes + `do_ratio` + interaction** | **0.87** | **1.26** |

![Actual vs predicted win rating](images/actual_vs_predicted.png)

The simple model gives star players at most about 10 wins, even when the real value is over 20. Adding the interaction (minutes × `do_ratio`) fixes most of this. A strong player adds more wins when he plays more minutes.

## Modelling choices

- **`poss` was left out.** Its correlation with minutes is 0.995, so it repeats the same information.
- **Cross-validation instead of one split.** The first model scored between 0.53 and 0.58 in the five folds, so the result does not depend on one lucky split.

## Limits

- `win_rating` may be calculated partly from minutes and efficiency. If so, part of the high R² reflects the formula behind the metric.
- The results show a relationship, not a cause. Better players also get more minutes.
- `do_ratio` is not reliable for players with only a few minutes.

## Tools

Python, pandas, scikit-learn, matplotlib, seaborn

The notebook is in Turkish. The base exercise is from the Workintech Data Science program; section 6 is my own extension.
