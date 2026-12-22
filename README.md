
# Customer Shopping Behavior Analysis & ML Segmentation

An end-to-end customer analytics project using Python, SQL, Power BI and machine learning to analyze retail purchasing behavior, identify customer segments and generate business recommendations.

## Business Problem

A retail business wants to understand customer purchasing patterns, product performance, subscription behavior and opportunities for targeted customer engagement.

### Business Questions

- Which product categories contribute the most revenue?
- Do subscribed customers spend more than non-subscribed customers?
- How do discounts and shipping methods relate to purchase amounts?
- How does revenue vary across demographic groups?
- Can machine learning identify meaningful customer segments?
- What business strategies could be developed for different customer groups?

## Dataset

The dataset contains 3,900 customer records and 18 attributes, including age, gender, purchase amount, product category, subscription status, review ratings, previous purchases and shipping preferences.

Dataset: `customer_shopping_behavior.csv`

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python (Pandas) | Data cleaning and feature engineering |
| PostgreSQL | SQL-based business analysis |
| Power BI | Interactive dashboard |
| Scikit-learn | Machine learning and model evaluation |
| NumPy | Numerical operations |
| Matplotlib & Seaborn | Data visualization |
| Jupyter Notebook | Analysis and documentation |
| GitHub | Project documentation |

## Project Workflow

### 1. Data Cleaning and Preparation

Implemented in `Customer_Shopping_Behavior_Analysis.ipynb`.

- Examined dataset structure, descriptive statistics and missing values.
- Handled 37 missing review ratings using category-level median imputation.
- Standardized column names.
- Created age group and purchase frequency features.
- Removed the redundant promo code column after checking its relationship with discount usage.
- Loaded the prepared dataset into PostgreSQL using SQLAlchemy.

### 2. SQL Analysis

Implemented in `customer_behavior_sql_queries.sql`.

Developed 10 business queries using GROUP BY, aggregate functions, CASE statements, subqueries, CTEs and window functions.

The analysis covers:

1. Revenue by gender.
2. Discount users spending above the average purchase amount.
3. Top five products by average review rating.
4. Average purchase amount by shipping method.
5. Subscribers versus non-subscribers.
6. Products with the highest proportion of discounted purchases.
7. Customer segmentation based on previous purchases.
8. Top three most purchased products within each category.
9. Subscription rates among repeat customers.
10. Revenue contribution by age group.

### 3. Power BI Dashboard

Implemented in `customer_behavior_dashboard.pbix`.

The interactive dashboard includes:

- Total customer count.
- Average purchase amount.
- Average review rating.
- Subscription status distribution.
- Revenue and sales by product category.
- Revenue and sales by age group.
- Interactive filters for customer and purchase attributes.

![Power BI Dashboard](dashboard.png)

### 4. Machine Learning - Customer Segmentation

Implemented in `customer_segmentation_ml.ipynb`.

The existing analytics project was extended with K-Means clustering to explore customer segments using demographic and purchasing attributes.

#### Feature Selection

The following numerical features were selected:

- Age
- Purchase Amount (USD)
- Previous Purchases

#### Methodology

- Selected relevant customer attributes.
- Included median imputation for missing numerical values where required.
- Standardized features using StandardScaler.
- Evaluated cluster configurations from K=1 to K=10 using the elbow method.
- Calculated silhouette scores for K=2 to K=10.
- Selected six clusters based on the highest silhouette score among the tested configurations.
- Trained the final K-Means model.
- Assigned customer segment labels and analyzed cluster characteristics.
- Visualized the customer segments using Matplotlib and Seaborn.

#### Model Evaluation

| Metric | Result |
|---|---|
| Algorithm | K-Means Clustering |
| Learning Type | Unsupervised Learning |
| Customer Records | 3,900 |
| Input Features | 3 |
| Selected Clusters | 6 |
| Silhouette Score | 0.2913 |

The silhouette score indicates modest cluster separation. The results are suitable for exploratory customer segmentation rather than evidence of strongly separated natural customer groups.

#### Customer Segmentation Results

| Segment | Customers | Avg. Age | Avg. Purchase (USD) | Avg. Previous Purchases |
|---|---:|---:|---:|---:|
| Young High Spenders | 622 | 30.09 | 81.65 | 16.04 |
| Older Occasional Shoppers | 631 | 57.99 | 68.29 | 10.99 |
| Young Repeat Shoppers | 668 | 29.74 | 54.53 | 39.80 |
| Older Budget Shoppers | 686 | 57.62 | 37.42 | 33.33 |
| High-Value Repeat Shoppers | 636 | 53.96 | 83.13 | 37.52 |
| Low-Value Occasional Shoppers | 657 | 34.77 | 36.88 | 13.17 |

[View Machine Learning Notebook](customer_segmentation_ml.ipynb)

## Key Findings

| Metric | Result |
|---|---:|
| Total Customers | 3,900 |
| Total Purchase Revenue | $233,081 |
| Average Purchase Amount | $59.76 |
| Average Review Rating | 3.75 |
| Subscribed Customers | 27% |
| ML Customer Segments | 6 |

### Business Insights

- Clothing contributes approximately 45% of total purchase revenue.
- Subscribers and non-subscribers have similar average purchase amounts.
- Discounted purchases do not demonstrate higher average purchase amounts in the dataset.
- High-Value Repeat Shoppers represent 16.3% of customers, with the highest average purchase amount of $83.13.
- Customer segmentation reveals differences in demographics, purchase amounts and historical purchase counts.

## Business Recommendations

| Customer Segment | Proposed Strategy |
|---|---|
| Young High Spenders | Personalized offers and retention campaigns |
| Older Occasional Shoppers | Re-engagement campaigns |
| Young Repeat Shoppers | Cross-selling and loyalty programs |
| Older Budget Shoppers | Value bundles and relevant promotions |
| High-Value Repeat Shoppers | Premium loyalty benefits |
| Low-Value Occasional Shoppers | Targeted engagement experiments |

These recommendations are proposed business strategies based on exploratory analysis. Their effectiveness has not been tested and would require controlled experiments or A/B testing.

## Limitations

- The K-Means model uses only three numerical features.
- The silhouette score of 0.2913 indicates modest cluster separation.
- Segment names are descriptive labels based on relative age, observed purchase amounts and previous purchase counts.
- Purchasing frequency, customer lifetime value and profitability were not directly modeled in the K-Means analysis.
- The scatter plot displays two features, while clustering uses three.
- Identified relationships do not establish causation.
- Proposed business strategies require experimental validation.

## Repository Structure

    .
    ├── Customer_Shopping_Behavior_Analysis.ipynb
    ├── customer_segmentation_ml.ipynb
    ├── customer_behavior_sql_queries.sql
    ├── customer_shopping_behavior.csv
    ├── customer_behavior_dashboard.pbix
    ├── dashboard.png
    └── README.md

## How to Run

### Machine Learning Analysis

Install the required Python libraries:

    pip install pandas numpy scikit-learn matplotlib seaborn jupyter

Open `customer_segmentation_ml.ipynb` in Jupyter Notebook or VS Code and execute the cells sequentially.

Keep the CSV dataset in the same directory as the notebook.

### Python and SQL Analysis

The original analytics notebook uses SQLAlchemy to connect to PostgreSQL. Install SQLAlchemy and the PostgreSQL driver required by your connection configuration.

For a psycopg2-based connection:

    pip install sqlalchemy psycopg2-binary

1. Create a PostgreSQL database.
2. Configure your local database credentials in the original notebook.
3. Execute the data preparation and database-loading cells.
4. Run the queries in `customer_behavior_sql_queries.sql`.

### Power BI Dashboard

1. Open `customer_behavior_dashboard.pbix` in Power BI Desktop.
2. Update the data source path if required.
3. Refresh the dashboard.

## Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning and Feature Engineering
- SQL Business Analysis
- Power BI Dashboard Development
- Unsupervised Machine Learning
- K-Means Clustering
- Feature Standardization
- Model Evaluation
- Customer Segmentation
- Business Analytics and Recommendations
