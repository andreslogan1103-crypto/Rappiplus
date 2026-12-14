📊 Business Performance Analysis & Dashboard Development
📌 Project Overview
This project focuses on the complete analytical lifecycle of a business dataset, including data cleaning, exploratory analysis, profitability assessment, customer behavior analysis, conversion funnel evaluation, retention analysis, A/B testing, and dashboard development in Power BI.
The objective was to assess the company's financial performance, identify opportunities for optimization in the customer journey, evaluate user retention, and determine whether a redesign of the checkout interface had a statistically significant impact on conversion rates.

🎯 Business Objectives
The project was designed to answer the following business questions:
Is the business profitable?
What products generate the highest revenue?
How are sales distributed geographically?
At which stage of the conversion funnel are users abandoning the process?
How well does the company retain users after registration?
Did the new checkout interface improve conversion rates?

🛠️ Tools & Technologies
Programming & Analysis
Python
Pandas
NumPy
SciPy
Statsmodels
Jupyter Notebook
Databases
SQL
PostgreSQL
Data Visualization
Power BI
Statistical Analysis
Cohort Analysis
Funnel Analysis
Z-Test for Two Proportions
A/B Testing

📂 Dataset Description
The analysis was based on several datasets containing information about:
Orders
Order date
Product information
Revenue
Customer attributes
Device and traffic source information
Catalog
Product information
Unit costs
Product categories
Marketing
Marketing channel
Campaign information
Advertising spend
User Behavior
Event tracking
Customer journey interactions
User retention activity
Experiment Data
Control group
Treatment group
Conversion outcomes

🧹 Data Cleaning & Preparation
A comprehensive data quality assessment was performed before starting the analysis.
Missing Values
Identified missing values across multiple datasets.
Replaced categorical missing values using the category "Unknown".
Duplicate Records
Removed 100 duplicated records from the orders dataset.
Date Processing
Converted date variables to datetime format.
Validated date consistency.
Financial Validation
Verified the relationship:

Total Amount = Quantity × Unit Price − Discount
No significant financial inconsistencies remained after cleaning.
Negative Transactions
Detected records with negative quantities and negative order values.
Removed inconsistent records from the analysis.
Outlier Detection

Extreme outliers were identified in product quantities for:
1. Laptop-Gaming-16GB
2. 0,000 – 20,000 units

These records distorted:
Revenue
Profit
Average Order Value
Product Rankings
As a result, 10 extreme outlier observations were removed before continuing the analysis.

💰 Profitability Analysis
Key Performance Indicators
KPI	Value
Revenue	$9.66M
Total Cost	$3.85M
Marketing Investment	$2.87M
Profit	$2.94M
Profit Margin	30.46%

Key Insight
The company operates profitably, generating approximately:
- $30.46 profit for every $100 in revenue.
  Average Order Value
- $385.81
Average Products per order
- 1.50 products

Top Selling Products
Vacuum-Pro-Black
Blender-XL-Red
Jacket-Winter-M
Sneakers-Urban-42
Laptop-Gaming-16GB
Key Insight
Sales are relatively balanced across products, reducing dependency on a single revenue source.

🔄 Conversion Funnel Analysis
Customer journey stages:
1, First Visit
↓
2, Select Item
↓
3, Add to Cart
↓
4, Begin Checkout
↓
5, Add Payment Information
↓
6, Purchase

Funnel Results
Stage	Users
First Visit	7,796
Select Item	7,582
Add to Cart	7,634
Begin Checkout	7,208
Add Payment Info	6,250
Purchase	6,240

Final Conversion Rate
- 80.04%

Critical Drop-Off Point
- Begin Checkout
↓
- Add Payment Information

USer Lost:
958
Business Insight
The checkout experience before the payment step represents the most important optimization opportunity within the purchase process.

👥 Cohort Retention Analysis
Cohort	Week 1	Week 2	Week 3
Jan-2025	42.84%	41.06%	40.32%
Feb-2025	42.31%	42.17%	43.98%
Mar-2025	41.38%	43.09%	42.18%
Apr-2025	42.34%	43.40%	41.28%
May-2025	41.20%	40.07%	41.85%

Key Insight
Retention remains stable across cohorts, fluctuating between:
- 40% - 44%
This indicates consistent user engagement after registration.

🧪 A/B Testing Analysis
Objective
Evaluate whether a redesigned checkout interface improves conversion rates.

Conversion Rates
Variant	Conversion Rate
Control	15.69%
Treatment	16.29%

Statistical Test
Two-proportion Z-Test

Results
p-value = 0.4161
α = 0.05

Conclusion
since:
P-Value > α
there is insufficient statistical evidence to conclude that the new checkout interface improves conversion performance.

📊 Power BI Dashboard

The project includes a multi-page dashboard containing:
Executive Overview
Revenue
Profit
Marketing Spend
Profit Margin
Average Order Value
Sales & Marketing Analysis
Revenue by Country
Revenue by Product
Marketing Spend by Channel
Funnel & Retention
Conversion Funnel
Cohort Retention Heatmap
A/B Testing
Conversion Comparison
Statistical Validation Results

🚀 Key Recommendations
1. Optimize the Checkout Experience
Focus on the transition:
- Begin Checkout → Add Payment Information

where the largest user loss occurs.
2. Maintain Current Retention Strategies
Current retention performance remains stable and healthy.
3. Develop Additional A/B Tests
Explore checkout improvements targeting the identified bottleneck.
4. Do Not Deploy the Tested Checkout Version Yet
The experiment did not demonstrate statistically significant improvements.

👨‍💻 Author
Camilo Andres Delgado
Data Analyst / Quality Analyst
📍 Bogotá, Colombia
📊 Data Analytics | Business Intelligence | SQL | Python | Power BI
⭐ Thank you for visiting this repository.
