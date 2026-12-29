# PriceWise: House Price Prediction

A 4-week machine learning project predicting California house prices, built during the **SkillMe Machine Learning Internship**.

| Week | Topic | Status |
|---|---|---|
| 1 | Explore the data and build a first price model | ✅ Done |
| 2 | Better models and avoiding overfitting | ⏳ |
| 3 | House price web app with Streamlit | ⏳ |
| 4 | Capstone: what-if explorer and final polish | ⏳ |

## Week 1: Explore the data and build a first price model

▶️ **Run it in Colab (all outputs visible):** https://colab.research.google.com/drive/1t7EEVfJm8hZKy3KNhgnMKKFqshIXEZo1
📓 Notebook in this repo: [`week1_house_prices.ipynb`](week1_house_prices.ipynb)

**Data:** scikit-learn's California Housing dataset, 20,640 census block groups from the 1990 census. The target `MedHouseVal` is the median house value in units of **$100,000**.

### Results (test set, 4,128 rows, `random_state=42`)

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Baseline (always predict the average price) | 0.906 | 1.145 | 0.000 |
| **Linear Regression** | **0.533** | **0.746** | **0.576** |

### What MAE means, in plain words

**MAE (Mean Absolute Error)** is how far off the prediction is on average.

- The **baseline**, which guesses the average price ($207k) for every house, is off by **about $90,600** per house on average.
- **Linear Regression** is off by **about $53,300** per house on average, **41% less error** than the baseline. ✅

**RMSE** is similar, but it squares errors first, so big misses count more. **R² = 0.576** means the model explains about 58% of the variation in prices (0 = no better than guessing the average, 1 = perfect).

### 3 observations from the plots

1. **Median income is by far the strongest signal** (correlation 0.69). Richer areas have pricier houses.
2. **House age on its own barely matters** (correlation 0.11). Old and new blocks span the full price range.
3. **Prices are capped at $500k.** 992 blocks (4.8%) sit exactly at 5.0, so the model can't learn the true value of the most expensive areas. That's a data limitation worth knowing about.

### Run it yourself

```bash
pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook week1_house_prices.ipynb   # then Kernel → Restart & Run All
```

Or just open the Colab link above and choose **Runtime → Run all**. No setup is needed.
