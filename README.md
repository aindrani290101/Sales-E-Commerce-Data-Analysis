# 🛍️ Sales & E-Commerce Analysis — 2024

---

## 📌 Project Overview

This project performs an end-to-end **Exploratory Data Analysis (EDA)** on 2024 e-commerce sales data — analyzing revenue by category, city-level order distribution, monthly trends, top products, and payment method preferences.

The core question this project answers:
> *Where is the business making money, who is buying, and how are they paying?*

---

## 💡 Headline Findings

| Metric | Value |
|---|---|
| 💰 Total Revenue | ₹ (run notebook to see) |
| 🏙️ Top City by Orders | run notebook |
| 📦 Top Revenue Category | run notebook |
| 🛒 Best Selling Product | run notebook |
| 💳 Favourite Payment Method | run notebook |

---

## 📁 Project Structure

```
Sales & E-Commerce/
│
├── Code/
│   ├── Sales&E-Commerce_Analysis.ipynb   # Main analysis notebook
│   └── practice.ipynb                    # Scratch / practice notebook
│
├── Data/
│   ├── E-Commerce sales data 2024.csv    # Main sales transactions
│   ├── customer_details.csv              # Customer information
│   └── product_details.csv              # Product catalog
│
├── Images/
│   ├── chart1_revenue_by_category.png    # Revenue breakdown by category
│   ├── chart2_orders_by_city.png         # Top 5 cities by order volume
│   ├── chart3_monthly_trend.png          # Monthly revenue trend Jan–Jun
│   ├── chart4_top_products.png           # Top 5 products by quantity sold
│   └── chart5_payment_methods.png        # Payment method distribution
│
└── README.md
```

---

## 📊 Charts & What They Show

### Chart 1 — Revenue by Category
![Revenue by Category](Images/chart1_revenue_by_category.png)

Bar chart showing total revenue split across product categories. Identifies which category drives the most income for the business.

### Chart 2 — Orders by City (Top 5)
![Orders by City](Images/chart2_orders_by_city.png)

Top 5 cities ranked by number of orders placed. Highlights geographic concentration of demand — useful for logistics and marketing focus.

### Chart 3 — Monthly Revenue Trend
![Monthly Trend](Images/chart3_monthly_trend.png)

Line chart tracking revenue from January to June 2024. Reveals seasonal patterns and growth or dip months.

### Chart 4 — Top 5 Products by Quantity Sold
![Top Products](Images/chart4_top_products.png)

Horizontal bar chart of the 5 highest-selling products by units sold. Drives inventory and restocking decisions.

### Chart 5 — Payment Method Distribution
![Payment Methods](Images/chart5_payment_methods.png)

Pie chart showing share of orders by payment method. Informs checkout UX decisions — which payment options to prioritize.

---

## 🔬 Methodology

### Step 1 — Data Loading & Inspection
```python
df = pd.read_csv('Data/E-Commerce sales data 2024.csv')
df.head(), df.shape, df.info(), df.describe(), df.isnull().sum()
```

### Step 2 — Data Cleaning & Feature Engineering
- Converted `Date` column to datetime
- Extracted `Month` and `Month_Name` for time-series analysis
- Created `Revenue = Quantity × Price` as the core metric

### Step 3 — Analysis & Visualization
5 business questions answered with grouped aggregations and charts:

| Question | Method |
|---|---|
| Which category earns most? | `groupby('Category')['Revenue'].sum()` |
| Which cities order most? | `value_counts().head(5)` |
| How does revenue trend monthly? | `groupby('Month')['Revenue'].sum()` |
| Which products sell most? | `groupby('Product')['Quantity'].sum()` |
| How do customers pay? | `value_counts()` on Payment_Method |

### Step 4 — Business Summary Report
Auto-generated summary printed at the end covering total orders, total revenue, average order value, top city, top category, best product, and favourite payment method.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, groupby aggregations |
| `matplotlib` | Bar, line, pie, and horizontal bar charts |
| `seaborn` | Enhanced chart styling |

---

## ▶️ How to Run

1. **Clone the repo**
```bash
git clone https://github.com/your-username/sales-ecommerce-analysis.git
cd "Sales & E-Commerce"
```

2. **Install dependencies**
```bash
pip install pandas matplotlib seaborn
```

3. **Open the notebook**
```bash
jupyter notebook Code/Sales&E-Commerce_Analysis.ipynb
```

4. **Run all cells** — charts save automatically to `Images/` folder

---

## 📝 Data Note

Three CSV files are used:

| File | Contents |
|---|---|
| `E-Commerce sales data 2024.csv` | Core transactions — Date, Product, Category, Quantity, Price, City, Payment_Method |
| `customer_details.csv` | Customer demographic information |
| `product_details.csv` | Product catalog and metadata |

---

## 👩‍💻 Author

**Indrani Abbireddy**
Data Analyst Portfolio Project
[GitHub](https://github.com/aindrani290101) · [LinkedIn](https://www.linkedin.com/in/indrani-nageswara-rao29/)
