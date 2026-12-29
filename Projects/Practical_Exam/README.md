<div align="center">

# ✈️ Airline Analytics Dashboard

### Flight pricing and route insights, built entirely in Microsoft Excel

![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-217346?style=for-the-badge)
![PivotTables](https://img.shields.io/badge/PivotTables-0A66C2?style=for-the-badge)
![PivotCharts](https://img.shields.io/badge/PivotCharts-6F42C1?style=for-the-badge)
![Slicers](https://img.shields.io/badge/Slicers-E36209?style=for-the-badge)

**300,153 flights** &nbsp;•&nbsp; **6 metro cities** &nbsp;•&nbsp; **6 airlines**

[Preview](#%EF%B8%8F-dashboard-preview) · [Overview](#-overview) · [Insights](#-key-insights) · [Structure](#%EF%B8%8F-workbook-structure) · [Author](#-author)

</div>

---

## 🖼️ Dashboard preview

<div align="center">

<img src="dashboard.png" width="100%" alt="Airline Analytics Dashboard with KPI cards, four charts and slicers for source city and airline">

</div>

## 🎯 Overview

This project turns a raw flight dataset into an interactive dashboard that answers four questions:

- Where do flights originate?
- How do fares differ by city, stops and cabin class?
- When do flights depart?
- Which fares are the most expensive?

## 📊 Headline metrics

<div align="center">

| 🛫 Total flights | 🎟️ Avg. price | ⏱️ Avg. duration | 🎯 Non-stop |
|:---:|:---:|:---:|:---:|
| **300,153** | **₹20,889.66** | **12.22 hrs** | **36,004** (12.0%) |

Median fare **₹7,425** · Range **₹1,105 – ₹1,23,071**

</div>

## 💡 Key insights

1. **Cabin class is a major price driver.** Business averages ₹52,540 against ₹6,572 for Economy, about 8x.
2. **More stops cost more within each class.** Economy rises from ₹4,013 (non-stop) to ₹6,813 (1 stop) and ₹9,142 (2+). Business rises from ₹27,846 to ₹54,687 and ₹70,128.
3. **The blended average hides that pattern.** Across both classes, 1-stop fares (₹22,901) look costlier than 2+ stop fares (₹14,113), because the class mix differs between groups.
4. **Delhi is the busiest and cheapest source.** It has the most flights (61,343) and the lowest average fare (₹18,951).
5. **Morning is the peak departure slot** with 71,146 flights. Late night has only 1,306.
6. **Vistara operates all the top-priced fares** shown in the Top 10 sheet.

### Economy fare by stops

```text
Non-stop   ████████░░░░░░░░░░  ₹4,013
1 stop     █████████████░░░░░  ₹6,813
2+ stops   ██████████████████  ₹9,142
```

## 🗂️ Workbook structure

```mermaid
flowchart LR
    A[(Dataset)] --> B[Pivot Table] --> C[Dashboard]
    A --> D[Top 10 Flight]
```

| Sheet | Purpose |
|---|---|
| `Dashboard` | KPI cards, four charts and slicers for airline and source city |
| `Pivot Table` | Aggregations that feed the charts and KPI cards |
| `Airline_Dataset` | Source data in an Excel table named `Dataset` |
| `Top 10 Flight` | Highest fares, using `LARGE` and `FILTER` (ties can add rows) |

## 📖 Data dictionary

<details>
<summary><b>Click to expand all columns</b></summary>

| Column | Description |
|---|---|
| `index` | Row identifier |
| `airline`, `flight` | Carrier and flight number |
| `source_city`, `destination_city` | Route |
| `departure_time`, `arrival_time` | Time-of-day bucket |
| `stops` | `0`, `1` or `2>=` |
| `class` | Economy or Business |
| `duration(Hour)` | Flight duration in hours |
| `price` | Fare in ₹ |

</details>


## 👨‍💻 Author

<div align="center">



### Alay Sakhiya

<a href="https://www.linkedin.com/in/alaysakhiya/"><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/linkedin/linkedin-original.svg" width="40" alt="LinkedIn"></a>
&nbsp;&nbsp;
<a href="https://github.com/Alaysakhiya"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" height="40" alt="GitHub"></a>

</div>

---

<div align="center">

⭐ **If you found this project useful, give it a star!** ⭐

</div>