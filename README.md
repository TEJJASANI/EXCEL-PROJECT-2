# 📊 Excel Sales Dashboard – KPI & Profit What-If Model

## 🔹 Overview

This project is an **interactive Excel sales dashboard** built using pivot tables, KPI cards, slicers, and a What-If profit model.
It converts raw sales data into **region-wise and category-wise business insights**.

---

## 📁 Key Features

* 📊 Pivot table: **Sales by Region × Category**
* 🎯 KPI Cards:

  * Total Sales → 195,217.76
  * Estimated Profit → 49,780.53
  * Discount % (input cell)
  * Sales–Profit Correlation → 0.77
* 🎛 Slicers for dynamic filtering (Region, Category)
* 🔮 What-If analysis to simulate **discount impact on profit**

---

## 🧮 Core Formulas

```excel
Month = TEXT(Order_Date,"mmm-yyyy")

Estimated Profit = Sales * (1 - Discount) * Profit_Margin

Correlation = CORREL(Sales_Range, Profit_Range)
```

---

## 📈 Insights

* Strong positive relationship between **sales and profit**
* Higher discounts reduce overall profitability
* Certain regions dominate specific product categories

---

## 🛠 Skills Demonstrated

* Pivot Tables
* KPI Dashboard Design
* What-If Analysis
* Correlation Analysis
* Slicer Interactivity

---

## 🚀 How to Use

1. Open **DASHBOARD** sheet
2. Use slicers to filter data
3. Change **Discount %** to test profit scenarios

---

## 👤 Author

**Tej Jasani**
Excel Dashboard | Sales Analytics | KPI Modelling

