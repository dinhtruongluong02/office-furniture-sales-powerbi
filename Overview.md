# E-Commerce Business Performance Analysis

This project analyzes e-commerce order performance, customer demographics, sales trends, and order cancellations using a 12-month sample dataset.

Link to the report (PowerBI Service: https://app.powerbi.com/reportEmbed?reportId=c667c6e3-2537-40fe-bcb6-64065224b4e2&autoAuth=true&ctid=1dd71fe7-08b2-4aeb-aa8f-b276a64f6884)

---

## 1. Objective

This analysis answers three primary business questions:

1. **How is the business performing?** (Orders, revenue, completion rates, and monthly trends)
2. **Who are the customers and what do they buy?** (Demographics, purchasing behavior, and product preferences)

---

## 2. Data Overview

The analysis is based on five relational CSV tables covering the period from September 24, 2023 to September 23, 2024 (9,999 total orders across 6,128 distinct customers).

| Table | Content & Key Fields |
| :--- | :--- |
| **orders** | One row per order (date, status, quantity, feedback, foreign keys) |
| **customer** | Customer details (customer id, age, gender) |
| **product** | Product details (product id, product type, SKU, unit price) |
| **payment** | Payment information (payment method and type) |
| **shipping** | Fulfillment details (shipping type and category) |

---

## 3. Data Cleaning

- Standardized inconsistent order status labels (such as misspelled "Completed" and "Cancelled" variations) into two definitive values.
- Split the combined `quantity:cost` column into separate numeric `quantity` and `cost` columns. The cost field is not used: it is only about 3.5% of the order value and is not documented, so revenue is calculated as quantity x unit price.
- Verified foreign key integrity across all tables: every order record successfully maps to a valid customer, product, payment, and shipping record.

---

## 4. Data Model

The project uses a standard star schema layout. Relationships are one-to-many from the dimension tables (`customer`, `product`, `payment`, `shipping`) to the central `orders` fact table, with filter direction flowing strictly from 
dimension to fact table.

<img width="1137" height="432" alt="Screenshot 2026-10-29 at 15 24 01" src="https://github.com/user-attachments/assets/3e21c93f-3759-4391-814e-6d76b9ec4c49" />

---

## 5. Key DAX Calculations

### Measures

```dax
// Revenue of completed orders only
M_revenue = 
CALCULATE(SUMX(orders, orders[quantity] * RELATED('product'[unit price])),orders[order status] = "Completed")

// Order completion rate
Complete rate = 
DIVIDE(CALCULATE(COUNTROWS(orders), orders[order status] = "Completed"), 
       COUNTROWS(orders))

// Average orders per customer
Orders per Customer = 
DIVIDE(COUNTROWS(orders), 
       DISTINCTCOUNT(orders[customer id]))

// Revenue per completed customer
Revenue per Customer = 
DIVIDE([M_revenue],
    CALCULATE(DISTINCTCOUNT(orders[customer id]), orders[order status] = "Completed"))

// Percentage of repeat customers
Repeat Customer Rate = 
VAR t = ADDCOLUMNS(VALUES(orders[customer id]), "n", CALCULATE(COUNTROWS(orders)))
RETURN 
    DIVIDE(COUNTROWS(FILTER(t, [n] > 1)), COUNTROWS(t))

// Age group categorization in customer table
M_Age Group = 
SWITCH(TRUE(),
    customer[age] <= 25, "18-25",
    customer[age] <= 35, "26-35",
    customer[age] <= 45, "36-45",
    customer[age] <= 55, "46-55",
    customer[age] <= 65, "56-65",
    "66-80")
```
---

## 6. Data Visualization 

<img width="1250" height="727" alt="Screenshot 2026-10-29 at 15 08 12" src="https://github.com/user-attachments/assets/72e66591-e6c7-4711-ae8d-c1b55457351e" />

<img width="1246" height="714" alt="Screenshot 2026-10-29 at 15 21 59" src="https://github.com/user-attachments/assets/98958c99-e433-4663-88ee-09d39cb420ff" />

---

## 7. Key insights

### Key Insights

#### 1. Business Performance
* **High Cancellation Rate Erodes Revenue:** Out of **9,999 total orders**, only **6,704 (67.05%)** were completed (generating **16.54M** in revenue), while **3,295 orders (32.95%)** were cancelled—representing a significant loss in potential revenue.
* **Office Chairs Dominate Product Revenue:** **Office Chair** is the clear top-selling category at **7.9M** ( approximately 48% of total revenue), followed by **Office Desk (4.9M)**, **Storage Cabinet (2.8M)**, and **Bookshelf (0.9M)**.
* **Steady Monthly Performance & Low Ratings:** After ramping up in October 2023 (**911 orders**), monthly order volume and revenue remained stable through August 2024 (with lower figures in Sep 2023 and Sep 2024 reflecting partial months). However, the **average rating of 3.19/5** indicates notable room for improvement in product quality or fulfillment experience.
* **Balanced Shipping Distribution:** Orders are distributed evenly across **Overnight**, **Express**, and **Standard** shipping methods, suggesting no single fulfillment tier overwhelmingly dominates customer preference.

#### 2. Customer Analysis
* **Strong Repeat Customer Base:** **44.5%** of unique customers (**6,128** total) placed **2 or more orders**, with an average of **1.63 orders per customer** and **3,467** in revenue per customer (completed orders only).
* **Balanced Gender Split:** Revenue is nearly evenly split between **Male (8.48M / 51.24%)** and **Female (8.07M / 48.76%)** customers.
* **Age Alone Doesn't Drive High-Value Spending:** Although the **66–80 age group** generates the highest total revenue (led by **1.95M** in Office Chairs), this is primarily because it spans a **15-year bracket** compared to **8- to 10-year brackets for the other groups** for the other groups. Spending per customer is similar across all ages, and **Office Chair** consistently leads every age group.

### Recommendations

1. **Investigate and Reduce the 32.95% Cancellation Rate**
   - Analyze cancelled orders by product type, payment method, and shipping type to pinpoint root causes (e.g., stockouts, long delivery times, or checkout friction). Even recovering a small fraction of cancelled orders would substantially lift completed revenue without extra marketing spend.
2. **Improve Customer Satisfaction (3.19/5 Avg. Rating)**
   - Audit low-rated orders—especially for **Office Chairs** and **Office Desks**, which drive **77%+** of total revenue—to identify defects, assembly issues, or shipping delays affecting customer experience.
3. **Leverage Cross-Selling & Bundling Around Office Chairs**
   - Since **Office Chair** leads across every age group, create targeted product bundles (e.g., *Office Chair + Office Desk* or *Storage Cabinet*) and upsell lower-performing categories like **Bookshelf (0.9M)** to increase Average Order Value (AOV).
4. **Capitalize on the 44.5% Repeat Customer Rate**
   - Launch a loyalty program or post-purchase email sequence tailored to existing buyers to maintain retention and convert one-time shoppers into repeat customers, rather than segmenting campaigns purely by age group.

