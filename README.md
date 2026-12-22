
# Customer Shopping Behavior Analysis & ML Segmentation

An end-to-end customer analytics project using Python, SQL, Power BI and machine learning to explore retail purchasing patterns, identify business opportunities and segment customers.

## Business Problem

The project investigates customer purchasing behavior to help a retail business understand spending patterns, product performance, subscriptions, discounts and opportunities for customer retention.

### Business Questions

- Which product categories contribute the most revenue?
- How does subscription status relate to spending?
- How do discounts and shipping methods relate to purchasing behavior?
- Can customers be grouped into meaningful segments?
- What targeted strategies could improve customer engagement?

## Dataset

The dataset contains 3,900 customer records with 18 attributes, including demographics, purchase amount, product category, review ratings, subscription status and purchase history.

Dataset: `customer_shopping_behavior.csv`

## Tools Used

| Tool | Purpose |
|---|---|
| Python (Pandas) | Data preparation and analysis |
| PostgreSQL | Business queries |
| Power BI | Interactive dashboards |
| Scikit-learn | Machine learning |
| Matplotlib & Seaborn | Data visualization |
| Jupyter Notebook | Analysis and documentation |
| GitHub | Project documentation |

## Project Workflow

### 1. Data Cleaning and Preparation

- Examined dataset structure and missing values.
- Handled 37 missing review ratings.
- Standardized column names.
- Created age groups and purchase frequency features.
- Removed redundant attributes.
- Loaded the processed dataset into PostgreSQL.

### 2. SQL Analysis

Developed 10 business queries using aggregations, joins where applicable, subqueries, CTEs and window functions to investigate:

- Customer spending patterns
- Product and category performance
- Discount usage
- Subscription behavior
- Customer segmentation
- Revenue contribution

### 3. Power BI Dashboard

Developed an interactive dashboard to visualize:

- Customer count and business KPIs
- Category performance
- Customer demographics
- Subscription distribution
- Purchase and revenue trends

![Power BI Dashboard](dashboard.png)

### 4. Machine Learning - Customer Segmentation

Extended the analytics project using K-Means clustering to discover customer segments based on demographic and purchasing attributes.

#### Methodology

- Selected age, purchase amount and previous purchases as input features.
- Standardized numerical features using StandardScaler.
- Applied K-Means clustering to 3,900 customers.
- Compared cluster configurations using the elbow method and silhouette score.
- Selected six clusters with a silhouette score of 0.2913.
- Visualized and interpreted the resulting customer segments.

#### Customer Segmentation Results

| Segment | Customers | Avg. Purchase Amount | Avg. Previous Purchases |
|---|---:|---:|---:|
| Young High Spenders | 622 | $81.65 | 16.04 |
| Older Occasional Shoppers | 631 | $68.29 | 10.99 |
| Young Repeat Shoppers | 668 | $54.53 | 39.80 |
| Older Budget Shoppers | 686 | $37.42 | 33.33 |
| High-Value Repeat Shoppers | 636 | $83.13 | 37.52 |
| Low-Value Occasional Shoppers | 657 | $36.88 | 13.17 |

[View Machine Learning Notebook](customer_segmentation_ml.ipynb)

## Key Findings

| Metric | Result |
|---|---:|
| Total customers | 3,900 |
| Total revenue | $233,081 |
| Average purchase amount | $59.76 |
| Average review rating | 3.75 |
| Subscribed customers | 27% |
| ML customer segments | 6 |
| Silhouette score | 0.2913 |

- Clothing accounts for approximately 45% of total revenue.
- Subscribers and non-subscribers have similar average purchase amounts.
- Discounted purchases do not show higher average spending.
- High-Value Repeat Shoppers represent 16.3% of the dataset and have the highest average purchase amount of $83.13.

## Business Recommendations

- Explore loyalty programs for high-value repeat shoppers.
- Develop targeted re-engagement campaigns for customers with fewer previous purchases.
- Explore cross-selling opportunities among repeat shoppers.
- Evaluate targeted promotions instead of broad discount programs.
- Validate proposed strategies through controlled A/B experiments.

## Limitations

- The silhouette score indicates modest separation between customer clusters.
- The clustering model uses only three input features.
- Segment names describe relative purchase patterns and do not establish customer profitability or loyalty.
- Business recommendations require experimental validation.

## Repository Structure

    Customer-shopping-behavior-analysis/
    ├── Customer_Shopping_Behavior_Analysis.ipynb
    ├── customer_segmentation_ml.ipynb
    ├── customer_behavior_sql_queries.sql
    ├── customer_shopping_behavior.csv
    ├── customer_behavior_dashboard.pbix
    ├── dashboard.png
    └── README.md

## How to Run

### Python and Machine Learning

    pip install pandas numpy scikit-learn matplotlib seaborn jupyter

Open the notebooks in Jupyter Notebook or VS Code and execute the cells sequentially.

The original analytics notebook requires PostgreSQL configuration for database-related operations. The machine learning notebook only requires the CSV dataset and Python libraries.

### SQL Analysis

Import the prepared dataset into PostgreSQL and execute the queries in `customer_behavior_sql_queries.sql`.

### Power BI

Open `customer_behavior_dashboard.pbix` in Power BI Desktop and update the data source path if required.

## Skills Demonstrated

- Exploratory Data Analysis
- Data Cleaning and Preprocessing
- SQL and Business Analytics
- Power BI Dashboarding
- Unsupervised Machine Learning
- K-Means Clustering
- Model Evaluation
- Customer Segmentation
- Data-Driven Business Recommendations
