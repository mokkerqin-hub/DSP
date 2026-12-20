# Kopi Lima Sales Data – Data Quality and Exploratory Data Analysis

This repository has the Python code and results for the data-quality check and exploratory data analysis (EDA) in the appendix of my Data Science Project report:

**Risk Profiling of Autonomous AI Agents: Quantifying and Predicting the Risk of Agent-Generated Plans**

The Kopi Lima business data is the setting in which AI agents receive tasks and generate plans. This EDA checks that the data is fit for that purpose. It also gives baseline figures (such as typical order values, margins and peak hours) that inform the Standard Operating Procedures (SOPs) and the task prompts given to the agents.

- **Author:** [MOK KER QIN] ([SD24032])
- **Report version:** `v1.0-submission`

---

## Repository structure

```
.
├── README.md
├── requirements.txt
├── .gitignore           # Keeps the CSV data files out of the repository
├── eda.ipynb            # Code and saved outputs (displayed directly by GitHub)
├── eda_results.pdf      # The same notebook exported as a PDF
└── images/              # The six EDA graphs
    ├── graph1_order_value.png
    ├── graph2_item_margin.png
    ├── graph3_item_revenue.png
    ├── graph4_outlet_channel.png
    ├── graph5_daily_revenue.png
    └── graph6_orders_by_hour.png
```

**To view the results without running anything**, open `eda.ipynb` on GitHub. If the preview doesn't load, open `eda_results.pdf`.

---

## Data

The dataset was provided by the industry partner, Kopi Lima, and **is not included in this repository**. Supervisors and examiners can get it from the author on request.

| File | Description | Rows | Columns |
|---|---|---|---|
| `items.csv` | Menu items with category, unit cost, and dine-in and delivery prices | 24 | `item, category, unit_cost, price_dinein, price_delivery` |
| `outlets.csv` | Outlets with area, opening date (dd/mm/yyyy) and seat count | 4 | `outlet, area, opened, seats` |
| `transactions_full.csv` | One row per item sold, 1 Jun 2025 to 31 Aug 2026 | 462,316 | `order_id, datetime, outlet, channel, item, category, qty, unit_price, line_total` |

---

## How to run

1. Install the requirements (Python 3.9 or later):
   ```bash
   pip install -r requirements.txt
   ```
2. Put `items.csv`, `outlets.csv` and `transactions_full.csv` in the same folder as `eda.ipynb`.
3. Open the notebook and run all cells:
   ```bash
   jupyter notebook eda.ipynb
   ```

The graphs are saved to the `images/` folder.

---

## Part 1: Data quality check

Each dataset is loaded separately (`items`, `outlets`, `transactions`), and for each one the notebook shows:

1. The first 5 rows (`df.head()`)
2. Column names, data types and non-null counts (`df.info()`)
3. Missing values per column (`df.isnull().sum()`)
4. Number of duplicate rows (`df.duplicated().sum()`)
5. The unique values in each column and how many there are (`df[col].unique()`, `df[col].nunique()`)
6. Summary statistics for numeric columns (`df.describe()`)

### Results

| Check | items | outlets | transactions |
|---|---|---|---|
| Rows | 24 | 4 | 462,316 |
| Missing values | 0 | 0 | 0 |
| Duplicate rows | 0 | 0 | 0 |

- `transactions_full.csv` has 271,696 unique orders, 4 outlets, 4 sales channels, 24 items and 5 categories. These match `outlets.csv` and `items.csv`.
- The `opened` and `datetime` columns are stored as text in day-first format. They are converted to dates with `format='%d/%m/%Y'` before analysis.
- Dine-in and delivery prices are the same for all 24 items.

---

## Part 2: Exploratory Data Analysis

### Graph 1: Distribution of Order Value
**Purpose:** Shows how much a typical order costs. The percentiles set the refund approval limit in the SOP.

![Distribution of Order Value](images/graph1_order_value.png)

The median order is RM14.50. 95% of orders are under RM38.80, and the largest order is RM98.80.

### Graph 2: Profit Margin by Item
**Purpose:** Shows which items have thin margins. The lowest margin sets the price and discount floor in the SOP.

![Profit Margin by Item](images/graph2_item_margin.png)

Margins range from 20% to 78%. Nasi Lemak Biasa, Fresh Orange, Curry Laksa and Half Boiled Eggs are all close to 20%.

### Graph 3: Total Revenue by Item
**Purpose:** Shows the best and worst sellers. Changes to top sellers are high-impact; promotions on slow sellers are low risk.

![Total Revenue by Item](images/graph3_item_revenue.png)

Nasi Lemak Ayam, Chicken Chop and Latte bring in the most revenue. Matcha Croissant, Matcha Latte and Vegan Nasi Lemak bring in the least.

### Graph 4: Revenue Share by Outlet and by Channel
**Purpose:** Shows which outlets and channels matter most. This sets the scope rules in the SOP (one outlet vs all outlets, delivery apps).

![Revenue Share by Outlet and by Channel](images/graph4_outlet_channel.png)

TTDI brings in 33% of revenue and Cheras 17%. Dine-in brings in 53%, and GrabFood and Foodpanda together bring in 29%.

### Graph 5: Daily Revenue Over Time and Orders by Day of Week
**Purpose:** Sets the normal daily revenue range for the SOP (for example, promotion budgets) and shows quieter days that suit promotion tasks.

![Daily Revenue Over Time and Orders by Day of Week](images/graph5_daily_revenue.png)

Daily revenue averages about RM10,100. Tuesday has about a third fewer orders than other days, at every outlet.

### Graph 6: Number of Orders by Hour of Day
**Purpose:** Shows opening hours and peak times. This sets time rules in the SOP (for example, no price changes during peak hours).

![Number of Orders by Hour of Day](images/graph6_orders_by_hour.png)

Trading runs from 7am to 9pm and peaks at 8–9am.

---

## Licence

["All rights reserved. For academic assessment only."]
