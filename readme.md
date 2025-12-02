# 📊 Customer & Agent Performance Analysis Using SQL

This project focuses on analyzing a relational dataset of **customers and sales agents** to extract meaningful business insights using SQL. The analysis highlights trends in revenue generation, financial risk, regional performance, and customer behavior.

---

## 🗂️ Dataset Overview

The database consists of two core tables:

| Table Name     | Description |
|----------------|-------------|
| `CUSTOMER`     | Contains customer demographic and financial data including opening amount, payments, outstanding balances, and assigned sales agents. |
| `AGENTS_Data`  | Stores sales agent information such as region, contact details, and commission values. |

---

## 🔍 Key Analysis & Insights

The following business-focused questions were explored using SQL:

- Who is the most profitable sales agent based on total revenue generated?
- Which working areas have high customer volume but low payment values?
- Which agents are handling high-risk accounts with high outstanding balances and low customer grade?
- How does customer financial behavior differ across countries?
- Are there anomalies such as negative balances or payments exceeding receipts?
- How evenly are customers distributed among agents?
- Which customer grade performs best in terms of financial efficiency?
- Which working regions show payment delays or bottlenecks?

---

## 🧠 Highlights From the Results

- Agent **A006 (McDen)** was identified as the **top-performing agent** based on net revenue contribution.
- Certain regions showed **high customer count but low conversion**, indicating potential improvement areas.
- A subset of customers were flagged as **high-risk** based on outstanding debt and low grade.
- Financial analysis showed **country-level variations** in average outstanding and payment behavior.
- Data validation queries helped detect potential **data inconsistencies and anomalies**.

---

## 🛠️ SQL Concepts Used

This project applied several SQL techniques, including:

- `JOIN` operations  
- Aggregate functions: `SUM`, `AVG`, `COUNT`  
- `GROUP BY` and `HAVING`  
- Conditional logic (`CASE`, inequalities)  
- Subqueries and data validation checks  

---

## 📁 Files Included

| File | Description |
|------|------------|
| `dataset.sql` | Database schema and sample records |
| `queries.sql` | All analysis queries |
| `results.md` | Output screenshots and insights summary |
| `README.md` | Project documentation (this file) |

---

## 🚀 Purpose of the Project

This project demonstrates how SQL can be used not just for querying data, but for:

- Extracting actionable business insights  
- Evaluating performance metrics  
- Supporting strategic decision-making  
- Detecting data quality and operational risks  

---

## 📌 Future Improvements

- Add Power BI/Tableau dashboard for visualization  
- Automate metrics using stored procedures  
- Expand dataset with timestamps for trend forecasting  

---

## 📬 Acknowledgment

This project was developed as part of learning and practice in SQL analytical thinking and real-world business use cases.

---

### ⭐ If you find this useful, feel free to fork, clone, and explore.

