# 🛒 BlinkIT Grocery Sales Dashboard

An end-to-end **Data Analytics** project that analyzes BlinkIT grocery sales data using **Python** for data cleaning and exploratory data analysis (EDA), and **Power BI** for building interactive dashboards with business insights.

---

# 📌 Project Overview

This project focuses on understanding sales performance, product trends, and outlet performance using business intelligence techniques. The raw dataset was cleaned using Python, analyzed through advanced EDA, and visualized using Power BI dashboards.

---

# 🎯 Project Objectives

- Clean and prepare raw grocery sales data.
- Perform Exploratory Data Analysis (EDA).
- Identify sales trends and business patterns.
- Build interactive Power BI dashboards.
- Generate actionable business insights.

---

# 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Power BI
- Git
- GitHub

---

# 📂 Project Structure

```
BlinkIT-Grocery-Sales-Dashboard/
│
├── data/
│   ├── BlinkIT-Grocery-Data.csv
│   └── blinkit_cleaned.csv
│
├── notebook/
│   ├── 02_data_cleaning.ipynb
│   └── 03_Advanced_EDA.ipynb
│
├── images/
│   ├── eda/
│   └── dashboard/
│
├── powerBi/
│   ├── blinkit_dashboard_1.pbix
│   ├── blinkit_dashboard_2.pbix
│   └── blinkit_dashboard_3.pbix
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

# 🧹 Data Cleaning

The dataset was cleaned using **Python (Pandas)** before analysis.

Cleaning steps included:

- Handling missing values
- Removing duplicate records
- Standardizing categorical values
- Correcting inconsistent text formatting
- Validating numerical columns
- Preparing the dataset for EDA and Power BI

---

# 📊 Exploratory Data Analysis (EDA)

Performed advanced EDA to understand the dataset and identify meaningful business trends.

Key analyses included:

- Sales Distribution
- Sales by Item Type
- Sales by Outlet Type
- Sales by Outlet Size
- Sales by Fat Content
- Sales by Location Tier
- Correlation Analysis
- Top & Bottom Performing Categories
- Visibility Analysis
- Weight Analysis
- Sales Trend Analysis

EDA visualizations are available in the **images/eda** folder.

---

# 📈 Power BI Dashboards

## Dashboard 1 – Executive Overview

Provides an overview of business performance.

**Includes:**

- Total Sales
- Average Sales
- Total Products
- Total Outlets
- Average Rating
- Sales by Item Type
- Sales by Outlet Type
- Sales by Outlet Size
- Sales by Fat Content
- Interactive Slicers

---

## Dashboard 2 – Product Performance Analysis

Analyzes product-level performance.

**Includes:**

- Product Sales
- Average Sales
- Customer Ratings
- Sales vs Rating
- Sales by Fat Content
- Product Performance Insights

---

## Dashboard 3 – Outlet & Location Analysis

Analyzes outlet performance across different locations.

**Includes:**

- Sales by Outlet Type
- Sales by Outlet Size
- Sales by Location Tier
- Outlet Establishment Trend
- Average Rating by Outlet
- Business Insights

---

# 💡 Key Business Insights

- Tier 3 locations generated the highest sales.
- Medium-sized outlets contributed the highest revenue.
- Supermarket Type 1 was the best-performing outlet type.
- Low Fat products contributed a larger share of total sales.
- Overall customer rating remained around 3.9/5.
- Newer outlets showed better sales performance.

---

# 📷 Dashboard Preview

### Dashboard 1 – Executive Overview

*(Add Dashboard 1 Screenshot Here)*

---

### Dashboard 2 – Product Performance Analysis

*(Add Dashboard 2 Screenshot Here)*

---

### Dashboard 3 – Outlet & Location Analysis

*(Add Dashboard 3 Screenshot Here)*

---

# 🚀 Future Improvements

- Connect Power BI with SQL Database
- Automate dashboard refresh
- Add sales forecasting
- Build customer segmentation analysis
- Deploy dashboard to Power BI Service

---

# ▶️ How to Run the Project

### Clone the Repository

```bash
git clone https://github.com/yourusername/BlinkIT-Grocery-Sales-Dashboard.git
```

### Navigate to the Project Folder

```bash
cd BlinkIT-Grocery-Sales-Dashboard
```

### Install Dependencies

Using **uv**

```bash
uv sync
```

or

```bash
uv pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

- `02_data_cleaning.ipynb`
- `03_Advanced_EDA.ipynb`

---

# 👨‍💻 Author

**Ritik**

If you found this project useful, feel free to ⭐ the repository.
