
# Mobile Sales Analysis Dashboard | Power BI

![Mobile Sales Dashboard](Mobile_Sales_Analysis_Dashboard.png)

## 1. Project Overview

The Mobile Sales Analysis Dashboard is an interactive Power BI project developed to analyze mobile sales performance across different brands, models, cities, payment methods, and time periods.

The dashboard provides a consolidated view of sales performance and helps identify business trends, customer preferences, and top-performing products.

## 2. Business Objectives

- Analyze overall mobile sales performance and revenue.
- Identify top-performing mobile brands and models.
- Understand sales distribution across different cities.
- Track monthly sales trends and daily order patterns.
- Analyze customer ratings and preferred payment methods.
- Generate meaningful insights to support business decisions.

## 3. Tools and Technologies

- **Microsoft Power BI** – Dashboard development and data visualization.
- **Power Query** – Data cleaning and transformation.
- **DAX** – Creating measures and calculating KPIs.
- **Power BI Data Modelling** – Establishing relationships between tables.

## 4. Data Preparation and Modelling

### Power Query

- Cleaned and transformed the mobile sales dataset.
- Corrected misspelled and inconsistent day names.
- Standardized inconsistent values.
- Created a separate Date Table using Power Query.

### Power BI Data Modelling

- Created a relationship between the Date Table and Mobile Sales Data table.
- Used the Date Table to support time-based analysis and filtering.

### DAX Measures

Created the following DAX measures:

**Total Orders**
```dax
Total Orders = SUM('Sales Data'[Units Sold])
```

**Total Sales**
```dax
Total Sales = SUMX('Sales Data','Sales Data'[Units Sold]*'Sales Data'[Price Per Unit])
```

**Total Transaction**
```dax
Total Transaction = COUNTROWS('Sales Data')
```

**Average Price**
```dax
Average Price = AVERAGE('Sales Data'[Price Per Unit])
```

## 5. Key Performance Indicators (KPIs)

- **Total Sales** – Total revenue generated from mobile sales.
- **Total Orders** – Total units sold.
- **Total Transaction** – Total number of records in the sales dataset.
- **Average Price** – Average price per unit.

## 6. Key Business Insights

- Apple and Samsung are among the leading brands in total sales.
- Identified top-performing mobile models based on sales.
- Monthly sales analysis highlights high- and low-performing periods.
- City-level analysis provides insights into geographical sales distribution.
- Saturday records the highest order volume among the days displayed.
- UPI is a significant payment method among the available payment options.
- Customer ratings provide an overview of customer feedback.

## 7. Business Recommendations

- Focus on high-performing brands and mobile models to maintain sales growth.
- Analyze lower-performing products to identify improvement opportunities.
- Use monthly sales trends to plan inventory and promotional activities.
- Strengthen marketing strategies in cities with lower sales performance.
- Monitor customer ratings to improve customer experience.
- Consider customer payment preferences when planning payment offers.

## 8. Interactive Dashboard Features

- **Year, Month and Brand Slicers** – Filter dashboard data dynamically.
- **Sales by Brand** – Compare sales performance across brands.
- **Top Mobile Models** – Identify best-performing products.
- **Sales by City** – Analyze geographical sales distribution.
- **Monthly Sales Trend** – Track sales performance over time.
- **Orders by Day Name** – Understand daily order patterns.
- **Payment Method Analysis** – Analyze customer payment preferences.
- **Customer Ratings** – Understand customer feedback.

## 9. Project Conclusion

The Mobile Sales Analysis Dashboard demonstrates how Power BI can transform raw sales data into meaningful business insights.

By combining Power Query, data modelling, DAX measures, and interactive visualizations, the project provides a clear overview of mobile sales performance, product trends, geographical distribution, and customer preferences.

## 10. Skills Demonstrated

- Data Cleaning and Transformation
- Power Query
- Power BI Data Modelling
- Date Table Creation
- DAX Measures
- KPI Development
- Data Visualization
- Interactive Dashboard Development
- Business Analysis

**Created by:** Yash Lahire

**GitHub:** https://github.com/the-yash-lahire

**LinkedIn:** https://linkedin.com/in/yash-lahire
