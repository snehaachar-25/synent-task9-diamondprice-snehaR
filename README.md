# synent-task9-diamondprice-snehaR
End-to-end diamond price prediction project with EDA, ML model and Streamlit web app (Synent Task 9)

#  Diamond Price Predictor: End-to-End Data Science Project

**Live app:** <paste your streamlit link here>

Synent Internship, Task 9

![App screenshot](images/app_screenshot.png)

## Problem Statement
Diamond prices depend on several characteristics, and it is hard for a buyer to know
whether a price is fair. This project builds a machine learning model that estimates a
diamond's price from its carat, cut, colour, clarity, depth and table, and deploys it as
a web app where a user enters the details and instantly gets a predicted price.

## Dataset
- **Source:** Diamonds dataset, Kaggle ("Diamonds"), also bundled with seaborn
- **Size:** 53,940 rows, 10 columns
- **Target:** `price` (US dollars)
- **Features used:** `carat`, `cut`, `color`, `clarity`, `depth`, `table`
- **Known issues:** duplicate rows, rows with zero dimensions, a few extreme outliers

## Approach
1. **Data collection:** loaded the dataset with seaborn and saved a raw copy in `data/`.
2. **Data cleaning:** removed duplicates, rows where x, y or z was 0 (impossible),
   and extreme outliers (y or z above 30 mm). Final size: ... rows.
3. **EDA:** price distribution, carat vs price, price by cut/colour/clarity, correlation heatmap.
4. **Model building:** one-hot encoding for categories, scaling for numbers, log
   transform on price, 80/20 train/test split (`random_state=42`).
   Compared Linear Regression and Random Forest.
5. **Deployment:** Streamlit app hosted on Streamlit Community Cloud.

### Key insights from EDA
- ... (for example: price is right-skewed, so a log transform helps)
- ... (for example: carat is the strongest driver of price)
- ... (for example: cut, colour and clarity look "backwards" in the boxplots because
  larger diamonds tend to have lower grades)

![Carat vs price](images/2_carat_vs_price.png)
![Correlation heatmap](images/4_correlation_heatmap.png)

## Results
| Model | RMSE | R² |
|---|---|---|
| Linear Regression | ... | ... |
| Random Forest | ... | ... |

**Best model:** ..., which explains about ...% of the variation in price, with a typical
error of about $... on unseen data.

![Actual vs predicted](images/5_actual_vs_predicted.png)

## Web App
The Streamlit app takes six inputs (carat, cut, colour, clarity, depth, table) and returns
an estimated price after clicking **Predict price**.

## Project Structure
```
├── app.py               Streamlit app
├── model.pkl            trained model (scikit-learn pipeline)
├── notebook.ipynb       cleaning, EDA and modeling
├── requirements.txt
├── results.csv          model comparison table
├── data/                raw and cleaned CSV
└── images/              charts
```

## How to Run Locally
```bash
git clone https://github.com/<your-username>/synent-task9-diamondprice-<yourname>.git
cd synent-task9-diamondprice-<yourname>
pip install -r requirements.txt
streamlit run app.py
```

## Tech Stack
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, joblib, Streamlit

## Limitations
- The model uses only 6 inputs and is trained on one dataset, so it may not match
  real market prices.
- Predictions for very large or unusual diamonds are less reliable.

## Author
[Sneha R] - [www.linkedin.com/in/sneha-achar25]
