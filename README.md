# August-Python-Class
An Excel project analyzing a year's worth of sales from a fictitious pizza sales place. The dataset encompasses details such as pizza type, size, quantity, price, and ingredients. The goal is to derive actionable insights to inform strategic decisions and optimize overall operational effectiveness.

## Table of Contents
- Project Overview
- Project Scope
- Project Objectives
- Expected Outcome
- Document Purpose
- Use Case
- Data Source
- Data Cleaning and Processing
- Data Analysis
- Data Visualization
- Recommendation
- Conclusion

### Project Overview
This project involves an in-depth analysis of a year's worth of sales data from a fictitious pizza place. The analysis is performed using Excel, providing valuable insights to drive strategic decisions and optimize operational effectiveness.

### Project Scope
The project covers a comprehensive analysis of pizza sales, including order details, orders, pizza types, and pizzas. The analysis spans a full year, providing a detailed view of operational performance during this period.

### Project Objectives
The primary objectives of this analysis are:

- **Sales Analysis:** Understand sales patterns over the year, identifying peak times and high-demand periods.
- **Product Performance:** Evaluate which types and sizes of pizzas are most popular and generate the most revenue.
- **Customer Preferences:** Analyze ingredient popularity and preferences to refine the menu offerings.
- **Operational Insights:** Uncover inefficiencies and areas for improvement in operations and supply chain management.

### Data Source
The dataset for this project is sourced from Maven [Analytics website](https://app.mavenanalytics.io/datasets?search=pizza) designed specifically for practice purposes. It is presented in an Excel file with four tables (Order Details, Orders, Pizza Types, and Pizzas) comprising 48,620, 21,350, 32, and 96 rows respectively, and 4, 3, 4, and 4 columns respectively. The dataset includes key attributes essential for a comprehensive analysis, such as:

![](https://github.com/OluwaseunOkundalaye/August-Python-Class/blob/main/Number%20of%20Customers%20Per%20Day.png)

```
Average Quantity=(Sum of Quantities)/(Count of Quantities)=  49,574/48,620=1
```

``` SQL
UPDATE 
	Financial_Consumer_Complaints
SET 
	Timely_Response = 'In progress'
WHERE
	Timely_Response IS NULL
```

| Student Name | Student Score |
|------------|------------|
| Seun | 78 |
| Tope | 55 |
| Ayo | 77 |

| Month_Name | Total No of Complaints |
|------------|------------------------|
| January    | 4883                   |
| February   | 4602                   |
| March      | 5335                   |
| April      | 5386                   |
| May        | 5608                   |
| June       | 5575                   |
| July       | 6474                   |
| August     | 5684                   |
| September  | 4765                   |
| October    | 4902                   |
| November   | 4626                   |
| December   | 4676                   |

``` Python
#Orders by Day of Week
sns.countplot(x='day_of_week', data=df,
              order=['Monday','Tuesday','Wednesday','Thursday','Friday','Saturday','Sunday'])
plt.title('Orders by Day of Week')
plt.xticks(rotation=45)
plt.show()
```
