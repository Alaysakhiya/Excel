<div align="center">

# 📊 Excel Fundamental Booster

**Solving student, sales and employee data problems with Excel formulas**

![Excel](https://img.shields.io/badge/Microsoft%20Excel-365%20%7C%202021-217346?style=for-the-badge)
![Focus](https://img.shields.io/badge/Focus-Formulas-1f6feb?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-PR.%201-f59e0b?style=for-the-badge)

[Overview](#-overview) • [Structure](#-workbook-structure) • [Features](#-features) • [Rules](#-business-rules) • [Getting Started](#-getting-started)

</div>

---

## 📌 Overview

A hands-on Excel project that applies core formulas to grading, discounts, lookups, summaries, and text and date operations.

<div align="center">

| 🎓 20 | 💰 20 | 👥 20 | 📇 30 |
|:---:|:---:|:---:|:---:|
| Student Records | Sales Records | Employee Records | Directory Entries |

</div>

## 📂 Workbook Structure

| Sheet | Purpose |
|---|---|
| 📋 **Instruction** | Project topics, tasks and checklist |
| 🎓 **Student Data** | Grading, score analysis, student lookup and text functions |
| 💰 **Sales Data** | Discounts, sales totals and record searches |
| 👥 **Employee Data** | Salary lookup, service duration and rounding |

## ✨ Features

### 🎓 Student Data

| Task | Functions |
|---|---|
| Assign grades from average marks | `IF`, `AVERAGE` |
| Flag students above 80 in both Math and Science | `IF`, `AND` |
| Count and average scores by condition | `COUNTIF`, `AVERAGEIF` |
| List students scoring above 80 in any subject | `FILTER` |
| Find a student's name by ID | `VLOOKUP` |
| Extract first names and change letter case | `LEFT`, `FIND`, `UPPER`, `LOWER` |
| Calculate age from date of birth | `DATEDIF`, `TODAY` |

### 💰 Sales Data

| Task | Functions |
|---|---|
| Apply a discount based on sales amount | Nested `IF` |
| Check eligibility by product or region | `IF`, `OR` |
| Total sales by product and by region | `SUMIF` |
| Search sales records | `VLOOKUP`, `XLOOKUP`, `XMATCH` |
| Find a salesperson's sale in a given month | `INDEX`, `MATCH`, `MONTH` |
| Reference cells indirectly or by offset | `INDIRECT`, `OFFSET` |

### 👥 Employee Data

| Task | Functions |
|---|---|
| Fetch salary by Employee ID | `XLOOKUP` |
| Return a full employee record | `INDEX` |
| Count days since joining | `DATEDIF`, `TODAY` |
| Round values | `ROUND`, `CEILING`, `FLOOR` |

## 📏 Business Rules

**Grading scale** (average of Math, Science and English)

| Average | ≥ 90 | ≥ 70 | ≥ 55 | ≥ 33 | < 33 |
|:---|:---:|:---:|:---:|:---:|:---:|
| **Grade** | A | B | C | D | F |

**Discount slabs** (sales amount above the value shown)

| Amount | 36,000 | 30,000 | 22,500 | 15,000 | 8,000 | 6,500 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Discount** | 20% | 17.5% | 15% | 11% | 7.5% | 5% |

Sales of 6,500 or less receive no discount.

## 🚀 Getting Started

> [!IMPORTANT]
> Use Microsoft 365 or Excel 2021 or later, as the workbook uses `XLOOKUP`, `XMATCH` and `FILTER`.

1. Download or clone this repository.
2. Open `PROJECT_1.xlsx` and start with the **Instruction** sheet.
3. Change an input cell to see the result update:

| Sheet | Cell | Input | Example |
|---|:---:|---|---|
| Student Data | `J34` | Student ID | `S018` |
| Sales Data | `M5` | Region | `North` |
| Sales Data | `M10` | Product | `Monitor` |
| Employee Data | `I5` | Employee ID | `3004` |

## 📁 Repository Structure

```
.
├── PROJECT_1.xlsx    # Excel workbook
└── README.md         # Project documentation
```

## 👤 Author

**Alay Sakhiya**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/alay-sakhiya-952b21412/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge)](https://github.com/Alaysakhiya)

---

<div align="center">

⭐ **If you found this project useful, please give it a star!** ⭐

</div>
