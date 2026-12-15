# Amazon Sales Performance Analysis | Python EDA 📊
A Python exploratory analysis of 50,000 Amazon sales transactions (January 2022 to November 2023) across six product categories and four regions, built to find what drives revenue and where growth can come from.

## 📌Highlights
- **Total performance:** **$32,866,573.74** in revenue from **149,970** units sold.
- **Revenue is volatile, not trending:** monthly revenue moved between **$1.27M** and **$1.45M,** peaking in January 2023 and dipping sharply in February 2023.
- **A balanced portfolio:** all six categories sit within about **$143,000** of each other. Beauty leads at $5.55M and Sports is lowest at $5.41M.
- **Regions are just as even:** the Middle East (about $8.30M) leads and Europe (about $8.11M) trails, a gap of roughly **$190,000.**
- **Quantity only partly explains revenue:** the correlation between units sold and revenue is 0.59.

##  🛠Tools
- `Python` (Pandas, NumPy, Matplotlib, Seaborn), Jupyter Notebook and
- `Excel` (cleaning and validation).

## ❓Business Problem
When every category and region performs about the same, there is no obvious winner to back. This project looks for where growth could come from and answers three questions for the business:
- How is the business performing overall, and how does it change over time?
- Which categories and regions drive revenue?
- What do customers buy, and what drives revenue per sale?

## 🔍 Project Scope & Methodology

| Component | Details |
| :--- | :--- |
| **Business&nbsp;case** | Find the revenue drivers and the levers most likely to grow sales. |
| **Stakeholders** | **Commercial / Sales leadership** (targets and growth), **Category and Product managers** (portfolio and pricing), and **Marketing** (regional campaigns and promotions). |
| **Measurement&nbsp;plan** | Track total revenue and units sold, monthly revenue, revenue by category and region, the spread of order quantities, and the correlation between quantity and revenue. |
| **Data&nbsp;preparation** | Cleaned and validated in Excel (missing and incorrect values), then converted date columns to `datetime` in Pandas and checked data types across all 13 columns. |
| **Data&nbsp;structure** | One row per order (13 columns), covering product, price, discount, quantity, region, payment, revenue, and customer rating fields. |
| **Analysis&nbsp;&amp;&nbsp;visuals** | Exploratory analysis in Python with 5 charts: sales trend, category performance, regional performance, order quantity distribution, and a correlation heatmap. |

## 📚Dataset
- **Source:** Amazon sales dataset of 50,000 order-level transaction data. Add source link
- **Columns:** `order_id`, `order_date`, `product_id`, `product_category`, `price`, `disounted_price`, `discount_percent`, `quantity_sold`, `customer_region`, `total_revenue`, `payment_method`, `rating` and `review_count`.

##  ☑️Business questions answered
- What are total revenue and units sold?
- How do sales change month to month and year to year?
- Which product categories earn the most?
- How do customers buy: what order quantities are typical?
- What is the relationship between quantity sold and revenue?

## 📈Key Analytical Findings
| S/N | Area | Result |
| :---: | :--- | :--- |
| 1 | **Overall** | **$32,866,573.74** revenue, **149,970** units (about **$657** per order) |
| 2 | **Trend** | Monthly revenue between **$1.27M** and **$1.45M**, with no steady rise or fall. **January 2023** peak, **February 2023** dip |
| 3 | **Categories** | **Beauty** $5,550,625, Books $5,484,863, Fashion $5,480,123, Home & Kitchen $5,473,133, Electronics $5,470,594, Sports $5,407,236 |
| 4 | **Regions** | **Middle East** about $8.30M, North America $8.28M, Asia $8.18M, Europe about $8.11M |
| 5 | **Order&nbsp;quantity** | Orders split almost exactly evenly across quantities **1 to 5** (about **20%** each) |
| 6 | **Correlation** | Revenue and quantity sold: **0.59** (moderate positive) |

<details>
  <summary><strong>See the charts</strong></summary>

### Sales trend	
![Sales Trend](images/01_sales_trend.png)

### Product category
![Product Category](images/02_product_category_performance.png)
  
### Regional performance
![Regional Performance](images/03_regional_performance.png)

### Customer purchasing behaviour
![Customer Purchasing Behaviour](images/04_customer_purchasing_behaviour.png)

### Correlation analysis
![Correlation Analysis](images/05_correlation_analysis.png)

</details>

## 📊Insights & Business Implications
- **Revenue looks driven by timing, not steady growth.** The swings point to seasonal demand or promotions, so the business is exposed to the dips.
- **No single category or region is a growth engine.** The balance is a strength, but it also means no segment can be relied on to lead.
- **Quantity does not fully explain revenue.** With a correlation of 0.59, price per unit and discounts are likely to matter as well.
- **Customers show no bulk-buying habit.** Quantities are spread evenly, so order size looks driven by individual product need.

## 💡Recommendations
1. **Find the highest-potential segment on purpose,** since the numbers do not point to one. Test category and regional campaigns and back whichever responds.
2. **Plan for the post-peak dip:** use targeted promotions or inventory changes to smooth the February slowdown.
3. **Test pricing and discount levels,** because quantity alone explains only part of revenue.
4. **Run targeted campaigns in Europe and Asia,** the two lowest regions, to see if the small gap can be closed.

## ⚠️Limitations
>[!Note]
>The distributions are unusually even (quantities at about 20% each, categories within 3% of each other), which can happen with simulated or practice data. Findings are best read as a demonstration of method.
>
>The data covers 23 months, so a seasonal pattern cannot be confirmed from two Februaries alone.
>
>Correlation shows association, not cause.

## 📂 Repository Structure

```text
├── images/
│   ├── 01_sales_trend.png
│   ├── 02_product_category_performance.png
│   ├── 03_regional_performance.png
│   ├── 04_customer_purchasing_behaviour.png
│   └── 05_correlation_analysis.png
├── project files/
│   └── Amazon sales performance.ipynb
└── README.md
```

## 📒 Project Files

| File / Folder | Description |
| :--- | :--- |
| [**images/**](https://github.com/Adaeze-Jennifer/amazon-sales-performance-analysis/tree/main/images) | Folder containing all 5 chart outputs (`01`–`05`) covering sales trends, categories, regions, order quantities, and correlation. |
| [**Amazon sales performance.ipynb**](https://github.com/Adaeze-Jennifer/amazon-sales-performance-analysis/blob/main/project%20files/amazon_sales_performance.ipynb) | Jupyter Notebook containing data cleaning, exploratory data analysis, and visualizations in Python. |
| **README.md**(https://github.com/Adaeze-Jennifer/amazon-sales-performance-analysis/blob/main/README.md
) | Executive summary, methodology, key findings, business implications, and recommendations. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |


[↑ Back to Top](#top)
