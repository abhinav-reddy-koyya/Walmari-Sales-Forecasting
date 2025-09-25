# 📊 Walmart Sales Forecasting

This project is an **end-to-end data science and visualization pipeline** for forecasting Walmart sales.
It combines **data preprocessing, time-series modeling, and interactive visualization** into a Streamlit web app.

---

## 🔹 What It Does

1. **Data Preprocessing**

   * Merges Walmart’s raw Kaggle datasets (`train.csv`, `features.csv`, `stores.csv`) into a single cleaned file (`walmart_clean.csv`).
   * Handles missing values and ensures the dataset is analysis-ready.

2. **Interactive Dashboard (Streamlit)**

   * Sidebar filters allow you to select a **Store** and **Department**.
   * Displays historical **Weekly Sales Trends**.
   * Provides forecasting options:

     * **Prophet** → Captures seasonality, trends, and holiday effects with confidence intervals.
     * **ARIMA** → Classical time-series model for sales forecasting.

3. **Forecasting**

   * Predicts sales for the next **N weeks** (user-defined).
   * Shows forecast with upper and lower bounds (for Prophet).

4. **Export Results**

   * Forecasted sales can be **downloaded as CSV** for further reporting or analysis.

---

## 🔹 Features

* 📂 Clean modular folder structure (`utils/` for preprocessing, forecasting, visualization).
* 📊 Interactive **Streamlit dashboard**.
* 🧮 Supports **Prophet** and **ARIMA** forecasting models.
* 📥 Exportable forecasts for business use.
* 🖼️ (Optional) Interactive Plotly charts with zoom, tooltips, and date range selection.

---

## 🔹 Installation & Usage

1. Clone the repository and create a virtual environment:

   ```bash
   python -m venv venv
   venv\Scripts\activate   # Windows
   source venv/bin/activate  # Mac/Linux
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Place the Kaggle dataset files inside:

   ```
   data/raw/
   ├── train.csv
   ├── test.csv
   ├── features.csv
   └── stores.csv
   ```

4. Run preprocessing (only first time):

   ```python
   from utils.preprocessing import load_and_merge, save_processed
   df = load_and_merge("data/raw")
   save_processed(df, "data/processed/walmart_clean.csv")
   ```

5. Start the app:

   ```bash
   streamlit run app.py
   ```

6. Open [http://localhost:8501](http://localhost:8501) in your browser.

---

## 🔹 Project Structure

```
walmart-sales-forecasting/
│── app.py                # Streamlit app
│── requirements.txt
│── README.md
│
├── data/
│   ├── raw/              # Original Kaggle CSVs
│   └── processed/        # Clean merged dataset
│
├── notebooks/            # Jupyter notebooks (EDA & Modeling)
│
├── models/               # Saved Prophet/ARIMA/XGBoost models
│
├── outputs/
│   ├── charts/           # Exported plots
│   └── forecast_results.csv
│
└── utils/
    ├── __init__.py
    ├── preprocessing.py  # Data merging & cleaning
    ├── forecasting.py    # Prophet/ARIMA/XGBoost models
    └── visualization.py  # Trend & correlation plots
```

---

## 🔹 Example Dashboard

* Sales trend for Store 1, Dept 1
* Prophet forecast with confidence intervals
* CSV download option

---

## 🔹 Why This Project?

Walmart sales are influenced by **holidays, seasonality, and macroeconomic factors** (CPI, unemployment, fuel prices).
This project helps analysts and businesses:

* Explore **historical sales patterns**.
* Predict **future sales** for better inventory & staffing decisions.
* Export forecasts for **business reporting**.
