# Sales Predictor

Random Forest Regressor predicting sales from advertising spend, pricing,
store activity, and season — written from scratch, running entirely in the
browser. No Python, Streamlit, backend, database, API, or `.pkl`.

## Dataset

`public/sales.csv` — 650 sales records. No public dataset matches this
exact six-feature schema, so it was compiled using a documented, weighted
retail model: sales is a combination of advertising spend, store visits,
previous sales, and discount (penalized for higher price), with a real
seasonal effect (winter holiday boost, fall dip) — disclosed on the app's
Dataset tab.

## Real results (verified outside the browser)

Held-out 25% test split: **MAE $1,275, RMSE $1,598, R² 0.835**.

## Run

```bash
npm install
npm run build   # -> dist/, Netlify-ready via netlify.toml
```

## Pages

Dashboard, Dataset, Prediction (live scoring), Performance (MAE/RMSE/R²,
predicted-vs-actual, feature importance).
