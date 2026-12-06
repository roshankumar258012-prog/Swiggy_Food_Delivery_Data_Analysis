# 🍔 Swiggy Food Delivery Data Analysis

**Student:** Roshan Kumar  
**Tool Used:** Python, Google Colab, Pandas, NumPy, Matplotlib & Seaborn

---

## 1. Project Overview

This project focuses on analyzing Swiggy Food Delivery data to understand customer preferences, food category performance, restaurant performance, delivery efficiency, and business growth opportunities.

The main objective is to identify important business insights from food delivery operations and provide data-driven recommendations to improve customer satisfaction, delivery services, and overall business performance.

This analysis is useful for food delivery businesses, restaurant owners, and business analysts.

## 2. Dataset

The dataset contains **15,000 rows and 15 original columns**. An additional feature, `Time_Period`, was created during analysis, making 16 columns in the final dataset.

### Dataset Columns

- Order_ID
- Customer_ID
- City
- Restaurant_Name
- Food_Category
- Order_Date
- Order_Time
- Order_Value
- Delivery_Time
- Rating
- Payment_Method
- Order_Status
- Distance_km
- Discount
- Delivery_Fee
- Time_Period (created feature)

### Analysis Requirements

1. Understand overall order and customer patterns.
2. Identify popular food categories and restaurants.
3. Analyze city-wise order distribution and performance.
4. Understand customer ratings, payment preferences, and order status.
5. Analyze ordering trends by day, hour, and time period.
6. Suggest ways to improve delivery services, customer satisfaction, and business growth.

**Date Range:** The exact minimum and maximum dates were not recorded in the notebook output. They can be calculated from the original dataset.

## 3. Data Preparation

### Checks Performed

- Checked dataset dimensions and data types.
- Checked duplicate records.
- Checked missing and hidden null values.
- Converted Order_Date into datetime format.
- Converted Order_Time into datetime format.
- Converted Delivery_Time into integer format.
- Checked outliers using box plots.

### Missing Values and Duplicates

- Total duplicate records found: 0.
- Hidden null values such as '-', 'n/a', 'missing', 'unknown', and 'null' were replaced with NaN for proper missing-value analysis.

### Outlier Treatment

The IQR (Interquartile Range) method was applied to:

- Order_Value
- Delivery_Time
- Distance_km
- Discount
- Delivery_Fee

Extreme values were capped at the calculated lower and upper IQR boundaries.

### Feature Engineering

A new column named `Time_Period` was created using Order_Time.

- Morning: 5 AM – 12 PM
- Afternoon: 12 PM – 5 PM
- Evening: 5 PM – 10 PM
- Night: 10 PM – 5 AM

### Cancelled and Returned Orders

Cancelled and Returned orders were retained in the dataset and analyzed separately through Order_Status.

- Delivered Orders: 14,083
- Cancelled Orders: 697
- Returned Orders: 220

The notebook does not exclude cancelled or returned orders from the overall Order_Value calculations. Therefore, the revenue figures represent total recorded order value, not confirmed realized revenue.

## 4. KPI Definitions

The following business KPIs are used in the analysis:

**1. Total Orders**

Total Orders = Count of Unique Order_ID

Result: 15,000

**2. Total Order Value**

Total Order Value = Sum of Order_Value

Result: ₹9,109,096.08

**3. Average Order Value**

Average Order Value = Total Order Value / Total Orders

Result: ₹607.27

**4. Delivery Rate %**

Delivery Rate = (Delivered Orders / Total Orders) × 100

Result: 93.89%

**5. Cancellation Rate %**

Cancellation Rate = (Cancelled Orders / Total Orders) × 100

Result: 4.65%

**6. Return Rate %**

Return Rate = (Returned Orders / Total Orders) × 100

Result: 1.47%

**7. Average Customer Rating**

Average Rating = Sum of Customer Ratings / Number of Rated Orders

Result: 3.99 / 5

**8. Average Delivery Time**

Average Delivery Time = Mean of Delivery_Time

Result: Approximately 43 minutes.

**Profit Margin:** Not calculated because product costs and operating expenses are not available in the dataset.

## 5. Dashboard / Visualization Preview

The project includes multiple visualizations created using Matplotlib and Seaborn.

Main visualizations include:

- Average Delivery Time by City
- Customer Satisfaction by City
- Delivery Time vs Customer Rating
- Revenue by Food Category
- Delivery Distance vs Delivery Time
- Customer Ratings by Food Category
- Popular Food Categories
- Top 10 Restaurants
- Payment Method Analysis
- Order Trends by Day and Hour

The final six-chart business analysis is available in the project notebook.

## 6. Key Findings

1. **Popular Food Category:** North Indian is the most popular category with 2,402 orders, followed by Biryani with 1,986 orders. This shows strong customer demand for Indian cuisine.

2. **Restaurant Performance:** Punjabi Tadka is the most popular restaurant with 634 orders, followed by The Curry House with 600 orders.

3. **City Performance:** Hyderabad has the highest order volume with 1,574 orders, while Chennai has the lowest with 1,462 orders.

4. **Customer Satisfaction:** The overall average customer rating is 3.99 out of 5, indicating good customer satisfaction.

5. **Payment Preferences:** UPI is the most preferred payment method, accounting for 41.84% of total orders.

6. **Delivery Performance:** Lucknow has the highest average delivery time at 43.78 minutes, while Mumbai has the lowest at 42.64 minutes.

7. **Delivery Time Impact:** Orders delivered within 11.93–26 minutes have an average rating of 4.24, whereas orders taking 68–82 minutes have an average rating of 3.56. This indicates that longer delivery times are associated with lower customer ratings.

8. **Ordering Trends:** 8 PM is the busiest ordering hour with 1,886 orders. Evening is the busiest time period.

9. **Order Status:** 93.89% of orders are delivered, 4.65% are cancelled, and 1.47% are returned.

10. **Customer Spending:** The average order value is ₹607.27, while the median is ₹558.46. Most customers prefer moderately priced orders.

## 7. Business Recommendations

1. **Improve Delivery Speed:** Optimize delivery routes and increase delivery partner availability in cities such as Lucknow, Chennai, and Kolkata to reduce delivery delays.

2. **Promote Popular Categories:** Focus on North Indian and Biryani food categories through combo meals, promotional offers, and special discounts.

3. **Increase Customer Satisfaction:** Improve food packaging, food quality, and delivery services to maintain customer ratings.

4. **Optimize Peak-Hour Operations:** Increase delivery partner availability and restaurant preparation capacity during evening hours, especially around 8 PM.

5. **Improve Low-Demand Categories:** Introduce attractive offers and marketing campaigns for Healthy and Continental food categories.

6. **Reduce Order Cancellations:** Monitor cancelled orders, identify common reasons, and improve restaurant coordination and delivery operations.

7. **Increase Customer Retention:** Introduce loyalty programs, referral rewards, and personalized discounts to encourage repeat purchases.

8. **Improve Restaurant Performance:** Study successful restaurants such as Punjabi Tadka and The Curry House to identify effective business practices.

## 8. How to Use the Project

1. Download the project notebook from this GitHub repository.
2. Open Google Colab.
3. Upload the `.ipynb` notebook.
4. Upload the original Swiggy Food Delivery CSV dataset.
5. Update the dataset file path if required.
6. Run all notebook cells sequentially.
7. Explore the analysis, graphs, business insights, and recommendations.

### Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 9. Limitations

- The dataset does not contain product costs or operating expenses, so actual profit and profit margin cannot be calculated.
- The analysis is based on the available dataset and may not represent all real-world food delivery operations.
- Customer feedback text and detailed cancellation reasons are not available.
- The dataset does not establish causal relationships between delivery time and customer ratings.
- The date range should be verified from the original CSV dataset.

---

## Conclusion

This project provides useful insights into food delivery operations, customer preferences, restaurant performance, revenue generation, and delivery efficiency.

The findings show that North Indian food is the leading category, UPI is the most preferred payment method, and evening is the busiest ordering period.

By improving delivery operations, promoting popular food categories, reducing cancellations, and focusing on customer satisfaction, food delivery businesses can improve operational efficiency and achieve sustainable business growth.

---

**Project:** Swiggy Food Delivery Data Analysis  
**Author:** Roshan Kumar  
**Category:** Data Analytics | Exploratory Data Analysis | Business Insights
