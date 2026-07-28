# customer_behavior_analysis
Customer behavior analysis using SQL, Python and Power BI
# Customer Shopping Behavior Analysis

An end-to-end data analysis project exploring transactional retail data to uncover deep insights into customer segments, purchasing patterns, product performance, and subscription behaviors.

## 📌 Project Overview
This project provides data-driven strategies for business growth by analyzing **3,900 consumer transactions** across various product categories. The analysis spans data engineering pipeline stages: cleaning and data transformation via Python, advanced relational database querying with SQL, and interactive executive reporting using Power BI.

## 🛠️ Tech Stack & Tools
* **Data Processing:** Python (`pandas`, `SQLAlchemy`)
* **Database Management:** PostgreSQL (`psycopg2`)
* **Business Intelligence:** Power BI Desktop

## 📊 Dataset Summary
* **Scale:** 3,900 rows | 18 columns
* **Demographics:** Age, Gender, Location, Subscription Status
* **Purchase Metadata:** Item, Category, Amount (USD), Season, Size, Color
* **Behavior Metrics:** Discount Usage, Previous Purchases, Purchase Frequency, Ratings, Shipping Types
* **Data Quality:** Handled 37 missing values within the `Review Rating` attribute via median category imputation.

## 🚀 Data Pipeline Architecture

### 1. Data Cleaning & Feature Engineering (Python)
The source data underwent programmatic cleaning and preparation steps:
* **Missing Value Imputation:** Null review scores were dynamically filled using the median rating of their respective product categories.
* **Feature Engineering:** 
  * Quantile-binned consumer ages into discrete demographics (`Young Adult`, `Adult`, `Middle-aged`, `Senior`).
  * Mapped text-based purchase frequencies into numeric intervals (`purchase_frequency_days`).
* **Redundancy Reduction:** Dropped the `promo_code_used` column after confirming perfect multicollinearity with `discount_applied`.
* **ETL Pipeline:** Leveraged `SQLAlchemy` to seamlessly export the cleaned dataframe into a target PostgreSQL database instance.

### 2. Relational Database Analytics (SQL)
Deep-dive querying was executed to solve major business directives, including:
* **Revenue Drivers:** Aggregating total financial contributions by gender and age segments.
* **Behavioral Cohorts:** Isolating high-value users who outspent average basket sizes despite using discount codes.
* **Customer Segmentation:** Classifying buyers into `New`, `Returning`, and `Loyal` tiers based on lifetime transactional volume.
* **Product Performance:** Identifying top-rated items and tracking internal product category dominance.

### 3. Interactive Visualizations (Power BI)
A consolidated dynamic executive dashboard was created to track KPI metrics at a glance:
* Cross-filtered views by Gender, Category, and Shipping preference.
* Core performance indicators: Average Purchase Amount ($59.76) and Average Review Rating (3.75).
* Granular breakdowns tracking sales vs. total volume across categories and age demographics.

## 📈 Strategic Business Recommendations
* **Subscription Ingestion:** Formulate targeted perks for the 73% non-subscriber demographic to capture steadier recurring revenue.
* **Loyalty Infrastructure:** Implement localized loyalty campaigns to keep the dominant "Loyal" cohort engaged.
* **Discount Control:** Optimize discount structures on highly-discounted goods (e.g., Hats, Sneakers) to salvage profit margins.
* **Targeted Marketing:** Direct premium express shipping promotions toward high-yield age demographics like Young Adults and Middle-aged professionals.

## 💻 Getting Started

### Prerequisites
Ensure your local environment has the required libraries installed:
```bash
pip install pandas psycopg2-binary sqlalchemy
```

### Execution Steps
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Run the Python ETL script to clean and ingest data into your local PostgreSQL instance.
3. Execute the analytical scripts located in the `/sql` directory against your database instance.
4. Open the `.pbix` file in the `/dashboard` directory using Power BI Desktop to explore the visuals.
