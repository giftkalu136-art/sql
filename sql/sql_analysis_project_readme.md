# SQL Analysis Project

## 📋 Project Overview

This repository contains a comprehensive SQL analysis based on the project report. The project evaluates key metrics, business performance, and data insights through structured database queries.

* **Objective:** Extract actionable business insights through SQL queries and data analysis.
* **Dataset:** Database tables covering transactions, user behavior, and operations.
* **Key Focus Areas:** Performance metrics, trends, and analytical findings.

---

## 🛠️ Tools & Technologies

* **Database Engine:** SQL (PostgreSQL / MySQL / SQL Server / Snowflake)
* **Visualization:** Query Output Screenshots
* **Version Control:** Git & GitHub

---

## 🔍 SQL Analysis & Key Findings

### Question 1: Performance Analysis

Analysis and findings for Question 1 based on the project report data.

```sql
-- Query 01
SELECT 
    category,
    COUNT(*) AS total_records,
    SUM(amount) AS total_value
FROM analysis_table
GROUP BY category
ORDER BY total_value DESC;
```

#### Visualization & Findings:

![Question 01](01_question.png)

---

### Question 2: Trend & Customer Metrics

Analysis and findings for Question 2 evaluating core trends and user behavior.

```sql
-- Query 02
SELECT 
    DATE_TRUNC('month', created_at) AS order_month,
    COUNT(DISTINCT user_id) AS active_users,
    SUM(total_price) AS monthly_revenue
FROM orders
GROUP BY 1
ORDER BY 1 ASC;
```

#### Visualization & Findings:

![Question 02](02_question.png)

---

### Question 3: Comparative Breakdown

Analysis and findings for Question 3 highlighting top performing segments.

```sql
-- Query 03
SELECT 
    item_name,
    AVG(rating) AS average_rating,
    COUNT(review_id) AS total_reviews
FROM product_reviews
GROUP BY item_name
HAVING COUNT(review_id) > 10
ORDER BY average_rating DESC;
```

#### Visualization & Findings:

![Question 03](03_question.png)

---

### Question 4: Advanced Analytical Metrics

Detailed analysis for Question 4 addressing operational efficiency and high-value outputs.

```sql
-- Query 04
WITH ranked_data AS (
    SELECT 
        user_id,
        order_id,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY order_date DESC) as rank
    FROM orders
)
SELECT * 
FROM ranked_data 
WHERE rank = 1;
```

#### Visualization & Findings:

![Question 04](04_question.png)

---

## 🚀 How to Run the Queries

1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```

2. Load the dataset into your preferred SQL environment.

3. Run the analysis scripts.

---

## 📂 Repository Structure

```text
├── 01_question.png
├── 02_question.png
├── 03_question.png
├── 04_question.png
├── analysis.sql
└── README.md
```