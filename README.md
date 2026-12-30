# House Price Prediction | Ames, Iowa

**How close were the estimates?** On 292 held-out sales, Gradient Boosting missed the final price by **$15,125 on average** in absolute terms. Predicting the training median for every home gave an average error of $56,621. The model reduced that error by **73.3%**.

[View the notebook](notebooks/house-prices.ipynb) · [Open in Colab](https://colab.research.google.com/drive/1wjJjCHHsj6XJYVLv73ybkvt9svtY5AlU?usp=sharing) · [Kaggle dataset](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data)

## Where were the estimates least reliable?

The largest average error occurred among the 63 homes that sold for more than $215,000. Estimates in this band fell short by $7,878 on average. The absolute error was much larger because positive and negative errors cancel when measuring bias.

![Actual and predicted prices with prediction errors for held-out sales](figures/errors.png)

| Actual sale price | Homes | Mean absolute error | Average direction of error |
|---|---:|---:|---:|
| Up to $131,000 | 90 | $12,303 | $7,216 too high |
| Over $131,000 to $164,945 | 69 | $10,234 | $528 too high |
| Over $164,945 to $215,000 | 70 | $12,112 | $1,897 too low |
| Over $215,000 | 63 | **$27,862** | $7,878 too low |

I used training-price quartiles to set the boundaries. The table groups homes by their final sale prices, so it can diagnose errors only after a sale.

## How did I choose the model?

I used 1,460 sales in Ames from 2006 through 2010. I removed the ID, treated the building class code as a category and reserved 20% of sales for final testing. The [training data plots](figures/sales.png) show a long upper tail in prices. I chose mean absolute error (MAE) because it expresses the average size of a miss in dollars.

I compared four approaches using the same five folds across 1,168 training sales. Each fitted pipeline learned its numerical medians, scaling and categorical encoding within the training fold. Missing categories received a separate label.

| Approach | Mean validation MAE |
|---|---:|
| Gradient Boosting | **$16,856** |
| Linear regression | $19,073 |
| Least Angle Regression with one active coefficient | $46,248 |
| Training median | $55,455 |

![Cross-validation errors for four regression approaches](figures/validation.png)

I refitted Gradient Boosting on all training sales. On the held-out set, RMSE was **$24,591** and R² was **0.915**. The model explained 91.5% of the variation in those sale prices. This score does not measure the percentage of correct predictions.

## What would I check next?

The random split tests performance on sales from the same historical market. Before estimating prices for later years, I would train on earlier sales and test on newer ones, compare errors across neighbourhoods and verify which features are available before a sale closes.

## Reproduce the results

I ran the analysis with Python 3.12. In a fresh virtual environment, run the following commands from the repository root.

~~~bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab notebooks/house-prices.ipynb
~~~

Run all cells in order. The notebook reads train.csv beside the notebook if present. Otherwise it downloads the [public copy used for this run](https://github.com/data-doctors/kaggle-house-prices-advanced-regression-techniques/blob/master/data/train.csv). Its dimensions and price summary matched the earlier notebook output. I could not verify every row against the original Drive file.

The figures folder contains exported charts. Model export is optional and disabled by default.

Analysis by [Dyana Gita Pratiwi](https://linkedin.com/in/dyanagita)
