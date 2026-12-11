# Logistic Regression in 6 Pictures

A visual, beginner-friendly walkthrough of logistic regression using the simplest possible data: **hours studied** vs **pass/fail** for 300 simulated students.

Companion to the Medium article: https://medium.com/@adwanijyoti30/logistic-regression-in-6-pictures-35cbfcd88513

## What you will see

- Why a straight line fails for a yes/no outcome, and how the S-shaped sigmoid fixes it
- How **b0** and **b1** shape the curve (steepness and position)
- The logit chain: probability → odds → log-odds → a straight line
- What "best fit" means: maximum likelihood and log-likelihood
- Train/test split, the confusion matrix, precision, recall and F1
- The accuracy trap: a model that always predicts "pass" scores 85%
- What happens to the estimates with more data (300 vs 5000 students)

The data is **simulated** from a known relationship (`logit(p) = -4 + 2 * hours`), so we can check how close the fitted model gets to the truth.

## Notebooks (run in this order)

| # | Notebook | What it does |
|---|---|---|
| 1 | `01_sigmoid_and_logit_experiments.ipynb` | Builds intuition: the logit chain, linear vs logistic regression, and experiments with b0 and b1 |
| 2 | `02_data_generation.ipynb` | Simulates the data and saves `students.csv` (300 students) and `students_5000.csv` (5000 students) |
| 3 | `Logistic_Regression_Pass_Fail.ipynb` | Splits the data, fits the model, evaluates it, and explains best fit and the effect of more data |

Notebook 3 reads the CSV files created by notebook 2. They are also included in this repo, so you can run notebook 3 on its own.

## How to run

```bash
git clone <this-repo-url>
cd <repo-folder>
pip install -r requirements.txt
jupyter notebook
```

Then open the notebooks in the order above and choose **Run All**. Each notebook saves its figures as PNG files in the same folder.

## Results snapshot (main notebook, 300 students)

| | True | Fitted |
|---|---|---|
| b0 (intercept) | -4 | -3.33 |
| b1 (slope) | 2 | 1.52 |
| 50% point (hours) | 2.0 | 2.19 |

| Test set (60 students) | |
|---|---|
| Accuracy | 91.7% |
| Baseline accuracy (always predict pass) | 85.0% |
| Fail class: precision / recall | 75% / 67% |

With 5000 students the estimates move close to the true values (b0 ≈ -4.22, b1 ≈ 2.05).

## Figures

| File | Created by | Shows |
|---|---|---|
| `figure1_line_vs_sigmoid.png` | notebook 3 | A straight line leaves the 0 to 1 range, the S-curve does not |
| `figure2a_b1_steepness.png`, `figure2b_b0_position.png` | notebook 1 | How b1 and b0 change the curve |
| `figure3_formula_strip.png` | notebook 1 | probability → odds → log-odds → line |
| `figure_logit_vs_probability.png` | notebook 1 | The same model on the log-odds scale (line) and probability scale (S-curve) |
| `figure_data_true_curve.png` | notebook 2 | Simulated students and the true curve |
| `figure_fitted_vs_true.png` | notebook 3 | Fitted vs true sigmoid |
| `figure4_best_fit.png` | notebook 3 | Best fit vs poor fits, with log-likelihoods |
| `figure5_split.png` | notebook 3 | Train/test split |
| `figure6_confusion_matrix.png` | notebook 3 | Confusion matrix heatmap |

## Notes

- **Reproducibility:** the data uses a fixed random seed (42), so you should get the same numbers as above. Small differences in library versions can change the last decimal places.
- **Deprecation warning:** newer scikit-learn versions print a `FutureWarning` for `LogisticRegression(penalty=None)`. It is harmless and the model still fits correctly.

## License

MIT. See the `LICENSE` file.
