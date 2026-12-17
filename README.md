# Customer Shopping Behavior Analysis
## Project Overview
This project analyzes 3,900 customer purchases across product
categories to understand spending patterns, customer segments, product
preferences, and subscription behavior. Python is used for data
preparation, PostgreSQL for business analysis, and Power BI for
interactive visualization.
## Objectives
- Explore customer spending patterns and revenue contribution.
- Compare purchasing behavior across demographics and subscription
  status.
- Identify highly rated, frequently purchased, and discount-dependent
  products.
- Segment customers based on purchase history.
- Present insights through an interactive dashboard.
## Tools & Technologies
- Python: Pandas
- Database / SQL: PostgreSQL
- Visualization: Power BI
- Exploration: df.info() and describe()
## Dataset
- Records: 3,900 purchases
- Columns: 18
- Key features:
  - Customer demographics: age, gender, location, subscription
    status
  - Purchase details: item, category, purchase amount, season, size,
    color
  - Shopping behavior: discounts, promo codes, previous purchases,
    purchase frequency, review rating, shipping type
- Missing data: 37 values in Review Rating
## Data Cleaning & Preparation
- Loaded the dataset using Pandas and inspected its structure and
  summary statistics.
- Imputed missing Review Rating values using the median rating of
  each product category.
- Standardized column names to snake_case.
- Created age_group by grouping customer ages.
- Created purchase_frequency_days from purchase data.
- Checked whether discount_applied and promo_code_used were
  redundant; dropped promo_code_used.
- Connected Python to PostgreSQL and loaded the cleaned DataFrame for
  SQL analysis.
## Analysis Questions
1. How does total revenue compare between male and female customers?
2. Which customers use discounts but still spend above the average
   purchase amount?
3. Which five products have the highest average review ratings?
4. How do average purchase amounts compare between Standard and Express
   shipping?
5. How do average spend and total revenue differ between subscribers
   and non-subscribers?
6. Which five products have the highest percentage of discounted
   purchases?
7. How many customers fall into the New, Returning, and Loyal segments?
8. What are the top three purchased products in each category?
9. Are customers with more than five purchases more likely to
   subscribe?
10. How much revenue does each age group contribute?
## Key Findings
- Revenue by gender: Male customers generated 157,890 in revenue,
  compared with 75,191 from female customers.
- Top-rated products: Gloves (3.86), Sandals (3.84), Boots (3.82),
  Hat (3.80), and Skirt (3.78).
- Shipping comparison: Average purchase amount was 60.48 for
  Express and 58.46 for Standard shipping.
- Subscription comparison: Subscribers had an average spend of
  59.49 and total revenue of 62,645; non-subscribers had an average
  spend of 59.87 and total revenue of 170,436.
- Most discount-dependent products: Hat (50.00%), Sneakers
  (49.66%), Coat (49.07%), Sweater (48.17%), and Pants (47.37%).
- Customer segments: 3,116 Loyal, 701 Returning, and 83 New
  customers.
- Repeat buyers: Among customers with more than five purchases,
  958 were subscribers and 2,518 were non-subscribers.
- Revenue by age group: Young Adult contributed 62,143;
  Middle-aged 59,197; Adult 55,978; Senior 55,763.
## Power BI Dashboard
An interactive Customer Behavior Dashboard was built in Power BI to
present customer, purchase, subscription, category, and age-group
insights visually.
Conclusion
The analysis highlights differences in revenue by gender, customer
segments, product ratings, discount usage, shipping preferences, and
subscription behavior. These findings can support decisions around
subscription benefits, customer loyalty programs, discount policy,
product positioning, and targeted marketing.
## Business Recommendations
- Promote exclusive benefits to encourage subscriptions.
- Reward repeat buyers through customer loyalty programs.
- Review discount policies while balancing sales and margin control.
- Highlight top-rated and best-selling products in campaigns.
- Focus marketing efforts on high-revenue age groups and
  Express-shipping users.
