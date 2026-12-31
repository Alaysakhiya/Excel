<div align="center">

# 📊 Data Intelligence Dashboard

### Customer transaction analysis and reporting, built in Microsoft Excel

![Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0zIDNoMTh2MThIM3ptMiAydjRoNlY1em04IDB2NGg2VjV6TTUgMTF2M2g2di0zem04IDB2M2g2di0zem0tOCA1djNoNnYtM3ptOCAwdjNoNnYtM3oiLz48L3N2Zz4=&logoColor=white)
![Pivot Tables](https://img.shields.io/badge/Pivot_Tables-0B6E4F?style=for-the-badge)
![Status](https://img.shields.io/badge/Final_Project-Completed-blue?style=for-the-badge)

[Overview](#-overview) • [Key Metrics](#-key-metrics) • [Features](#-features) • [Structure](#-workbook-structure) • [Insights](#-insights) • [How to Use](#-how-to-use)

</div>

---

## 🎯 Overview

This project turns **250 customer transactions** (April 2024 to April 2025) into an interactive Excel dashboard, supporting analysis and a written sales story.

```mermaid
flowchart LR
    A[🗂️ Dataset] --> B[🧮 Formulas] --> C[🔁 Pivot Tables] --> D[📊 Dashboard] --> E[📖 Storytelling]
```

## 💎 Key Metrics

<div align="center">

| 💰 Total Revenue | 🧾 Orders | 📦 Units Sold | 👥 Customers | 🛒 Avg. Order Value |
|:---:|:---:|:---:|:---:|:---:|
| **₹2,29,192** | **250** | **753** | **50** | **₹917** |

</div>

## ✨ Features

| Area | What’s inside |
|---|---|
| 📊 **Dashboard** | KPI cards, pivot charts (bar, line, doughnut), slicers for segment and payment method, date timeline |
| 🔍 **Customer search** | `FILTER` returns every transaction for a customer name or ID |
| 🏆 **High-value customers** | `UNIQUE`, `XLOOKUP`, `COUNTIFS`, `SUMIFS`, `RANK.EQ` and `FILTER` pick the top 10 |
| 📅 **Date functions** | `TODAY`, `NOW` and `DATEDIF` for timestamps and customer tenure |
| 🔺 **Visual indicators** | Arrow icon sets and top-10 highlighting |
| 🧪 **What-if analysis** | Scenario Manager (unit price) and Goal Seek (quantity) |
| 📈 **Regression** | Quantity vs. total amount using the Data Analysis ToolPak |
| 🔤 **Text functions** | Customer initials with `TEXTSPLIT`, `LEFT` and `TEXTJOIN` |

## 🗂 Workbook Structure

| Sheet | Purpose |
|---|---|
| `Task` | Project brief |
| `Dataset` | Raw transaction table and helper calculations |
| `Pivot Table` | Summaries that feed the analysis |
| `Dashboard` | Interactive visual report |
| `Filter Cust` | Search by customer name or ID |
| `High Value Cust` | Customer ranking |
| `Scenario Summary` | Scenario Manager results |
| `Linear Regression` | Regression output and scatter chart |
| `Storytelling` | Sales story and recommendations |

## 💡 Insights

### 🌍 Regional sales

| Region | Sales | Share |
|---|---:|---|
| East | ₹59,288 | 🟩🟩🟩🟩🟩 25.9% |
| North | ₹50,808 | 🟩🟩🟩🟩 22.2% |
| West | ₹41,409 | 🟩🟩🟩 18.1% |
| Central | ₹41,288 | 🟩🟩🟩 18.0% |
| South | ₹36,399 | 🟩🟩 15.9% |

### 🥇 Top 5 customers

| Rank | Customer | Total spent |
|:---:|---|---:|
| 1 | Mark Carter | ₹15,660 |
| 2 | Edward Mitchell | ₹11,920 |
| 3 | Barbara Young | ₹10,650 |
| 4 | Patricia Moore | ₹9,800 |
| 5 | Paul Baker | ₹8,310 |

### 📌 Highlights

- **Laptops and smartphones** bring in about **59%** of revenue.
- **Bookshelves** sell the most units (102) and appear in the most orders (35).
- **January 2025** was the best month, at about ₹25,800.
- **The top 10 customers** contribute about 41% of sales.



---

<div align="center">

⭐ **If you like this project, give it a star!**

### 🤝 Let’s Connect

**Created by Alay Sakhiya**

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik00IDloNHYxMkg0ek02IDNhMi4zIDIuMyAwIDExMCA0LjZBMi4zIDIuMyAwIDAxNiAzem00IDZoMy44djEuN2MuNi0xIDEuOS0yIDMuOC0yIDMgMCAzLjQgMiAzLjQgNC42VjIxaC00di02LjhjMC0xLjMgMC0yLjcwMC0xLjcwMC0yLjcwMHMtMS45MDAgMS4zMDAtMS45MDAgMi43MDBWMjFoLTMuNHoiLz48L3N2Zz4=&logoColor=white)](https://www.linkedin.com/in/alaysakhiya/)
[![GitHub](https://img.shields.io/badge/Follow_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Alaysakhiya)

</div>