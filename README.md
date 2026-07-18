# 🍕 Pizza Sales Dashboard | Power BI

Interactive Power BI dashboard analyzing pizza sales data to uncover sales trends, customer preferences, product performance, and business insights. Built using Power BI, Excel, Power Query, and DAX.

---

## Preview

> Add dashboard screenshots here.

```
images/
├── dashboard-1.png
├── dashboard-2.png
```

---

## Project Overview

This project analyzes pizza sales data and transforms raw Excel data into an interactive business intelligence dashboard. Dashboard helps stakeholders monitor KPIs, identify top-performing pizzas, understand customer ordering behavior, and support data-driven decisions.

---

## Objectives

- Analyze overall sales performance
- Identify best-selling pizzas
- Track revenue trends
- Understand customer ordering patterns
- Compare pizza categories and sizes
- Create interactive reports for business decisions

---

## Tools & Technologies

- Power BI
- Microsoft Excel
- Power Query
- DAX
- Data Modeling

---

## Dataset

Source: Pizza Sales Dataset (Excel)

Dataset includes:

- Order ID
- Order Date
- Pizza Name
- Pizza Category
- Pizza Size
- Quantity
- Unit Price
- Total Price

---

## Dashboard Features

### KPI Cards

- Total Revenue
- Total Orders
- Total Pizzas Sold
- Average Order Value
- Average Pizzas per Order

---

### Sales Analysis

- Revenue Trend
- Daily Sales
- Monthly Sales
- Weekly Sales

---

### Product Analysis

- Best Selling Pizzas
- Worst Selling Pizzas
- Revenue by Pizza Category
- Revenue by Pizza Size

---

### Interactive Filters

- Pizza Category
- Pizza Size
- Month
- Date

---

## Key Business Insights

- Identified highest revenue-generating pizzas.
- Compared sales across pizza categories.
- Found peak sales periods.
- Measured average customer spending.
- Analyzed ordering trends for business optimization.

---

## DAX Measures Used

```DAX
Total Revenue = SUM(Sales[Total Price])

Total Orders = DISTINCTCOUNT(Sales[Order ID])

Total Pizzas Sold = SUM(Sales[Quantity])

Average Order Value =
DIVIDE([Total Revenue],[Total Orders])

Average Pizzas Per Order =
DIVIDE([Total Pizzas Sold],[Total Orders])
```

---

## Project Structure

```
Pizza-Sales-Dashboard/
│
├── PIZZA_SALES_DASHBOARD.pbix
├── pizza_sales.xlsx
├── README.md
├── images/
│   ├── dashboard-1.png
│   └── dashboard-2.png
```

---

## Skills Demonstrated

- Data Cleaning
- Data Transformation
- Power Query
- DAX
- Data Modeling
- Dashboard Design
- Business Intelligence
- Data Visualization
- KPI Development
- Analytical Thinking

---

## Business Impact

Dashboard enables stakeholders to:

- Monitor sales performance
- Improve inventory planning
- Increase revenue opportunities
- Identify popular products
- Make data-driven decisions

---

## Future Improvements

- Customer Segmentation
- Profit Analysis
- Forecasting
- Store-wise Analysis
- Time Intelligence
- Advanced DAX Measures
- Drill-through Reports

---

## Author

**Utkarsh Kadam**

Data Analyst | SQL | Python | Power BI | Excel

LinkedIn: https://linkedin.com/in/your-profile

GitHub: https://github.com/your-username

Email: your-email@example.com

---

## If useful

Give repository ⭐
