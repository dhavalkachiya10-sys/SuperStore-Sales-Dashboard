<div align="center">

# -- ! Superstore Sales Dashboard ! --
### *Interactive Business Intelligence Dashboard for Sales, Profit & Discount Analysis*

### Explanation Video Link: https://drive.google.com/file/d/11ElQw-GAdcSYss3Qgla_bV3CMSwVpK4h/view?usp=drive_link

<br/>

> *"Data is only as useful as the story it tells — turn raw rows into decisions."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [📥 Part A — Dataset](#-part-a--dataset)
- [📊 Part B — Dashboard Design & KPIs](#-part-b--dashboard-design--kpis)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [🚀 How to Use](#-how-to-use)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

The **Superstore Sales Dashboard** is an interactive, single-page business intelligence report built on the well-known *Sample – Superstore* retail dataset. It summarises sales, profit, quantity and discount performance through four headline KPI cards, three bar charts and two interactive slicers (**Region** and **Category**).

This project is designed to:
- Practise data cleaning, modelling and visualisation end to end
- Build KPI cards and bar charts that answer real business questions
- Use slicers to let viewers filter every visual at once
- Apply a consistent dark theme with a red accent for a clean, professional look

---

## 🎯 Problem Statement

> **Objective:** Build an interactive dashboard that helps a retail manager quickly understand *what is selling, where profit comes from, and how discounting behaves* across regions and product categories.

| 📂 Business Question | 📄 Visual | 🔍 What it Shows |
|----------------------|-----------|------------------|
| How is the business doing overall? | KPI Cards | Total Sales, Total Profit, Total Quantity, Average Discount |
| Which product category sells the most? | Bar Chart | Sales by Category |
| Which region earns the most profit? | Bar Chart | Profit by Region |
| Which products drive revenue? | Bar Chart | Top 5 Sub-Categories by Sales |
| Can I focus on one segment? | Slicers | Filter by Region and Category |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🎛️ **Interactive Slicers** | Region and Category dropdowns (default: *All*) filter every visual |
| 📌 **KPI Cards** | Four at-a-glance metrics at the top of the page |
| 📊 **Sales by Category** | Compares Technology, Furniture and Office Supplies |
| 🌍 **Profit by Region** | Ranks West, East, South and Central by profit |
| 🏅 **Top 5 Sub-Categories** | Highlights the best-selling product lines |
| 🎨 **Dark Theme Design** | Charcoal background with red accents and data labels on every bar |

---

## 🏗️ Project Structure

```
📦 superstore-dashboard/
│
├── 📄 Sample - Superstore.csv     ← Raw dataset (9,994 rows × 21 columns)
│
├── 🖼️ Dashboard_Screenshot.png    ← Final dashboard preview
│
└── 📄 README.md                   ← Project documentation
```

---

## 🔄 Project Workflow

```
Raw Dataset (CSV)
        │
        ▼
┌─────────────────────────────┐
│  Load & Inspect Data        │  ← 9,994 rows, 21 columns
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Clean & Transform          │  ← Fix data types, dates, headers
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Create Measures            │  ← Sales, Profit, Quantity, Avg Discount
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Build Visuals & Slicers    │  ← KPI cards + 3 bar charts + 2 slicers
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Format & Publish           │  ← Dark theme, red accent, data labels
└─────────────────────────────┘
```

---

## 📥 Part A — Dataset

### 📝 1. About the Data

The dataset contains transaction-level retail orders from a fictional US superstore, covering customers, products, shipping details and financial results.

| Property | Value |
|----------|-------|
| 📄 **File** | `Sample - Superstore.csv` |
| 📏 **Size** | 9,994 rows × 21 columns |
| 📅 **Order Dates** | 2014 – 2017 |
| 👥 **Unique Customers** | 793 |
| 🧾 **Unique Orders** | 5,009 |
| 🗺️ **States Covered** | 49 |
| ✅ **Missing Values** | None |

### 🗂️ 2. Column Reference

| Group | Columns |
|-------|---------|
| 🆔 **Identifiers** | `Row ID`, `Order ID`, `Customer ID`, `Product ID` |
| 📅 **Dates & Shipping** | `Order Date`, `Ship Date`, `Ship Mode` |
| 👤 **Customer** | `Customer Name`, `Segment` |
| 📍 **Location** | `Country`, `City`, `State`, `Postal Code`, `Region` |
| 📦 **Product** | `Category`, `Sub-Category`, `Product Name` |
| 💰 **Metrics** | `Sales`, `Quantity`, `Discount`, `Profit` |

### 🔠 3. Dimensions Used in the Dashboard

| Field | Role in Dashboard |
|-------|-------------------|
| `Region` | Slicer + Profit by Region axis |
| `Category` | Slicer + Sales by Category axis |
| `Sub-Category` | Top 5 Sub-Categories axis |
| `Sales` | KPI + bar values |
| `Profit` | KPI + bar values |
| `Quantity` | KPI |
| `Discount` | KPI (average) |

---

## 📊 Part B — Dashboard Design & KPIs

### 📌 4. KPI Cards

| KPI | Value | Calculation |
|-----|-------|-------------|
| 💵 **Total Sales** | **1.87M** | Sum of `Sales` |
| 💹 **Total Profit** | **226.10K** | Sum of `Profit` |
| 📦 **Total Quantity** | **31K** | Sum of `Quantity` |
| 🏷️ **Average Discount** | **15.82 %** | Average of `Discount` |

### 📊 5. Sales by Category

> Horizontal bar chart comparing total sales across the three product categories.

| Category | Sales |
|----------|-------|
| Technology | 0.50M |
| Furniture | 0.50M |
| Office Supplies | 0.49M |

### 🌍 6. Profit by Region

> Horizontal bar chart ranking regions by total profit.

| Region | Profit |
|--------|--------|
| West | 0.09M |
| East | 0.06M |
| South | 0.04M |
| Central | 0.03M |

### 🏅 7. Sales by Sub-Category (Top 5)

> Horizontal bar chart showing the five highest-selling sub-categories.

| Rank | Sub-Category | Sales |
|------|--------------|-------|
| 1 | Phones | 0.26M |
| 2 | Storage | 0.18M |
| 3 | Tables | 0.17M |
| 4 | Paper | 0.06M |
| 5 | Supplies | 0.05M |

### 🎛️ 8. Slicers

| Slicer | Options | Default |
|--------|---------|---------|
| 🌍 **Region** | Central, East, South, West | All |
| 📦 **Category** | Furniture, Office Supplies, Technology | All |

> Selecting a value in either slicer instantly updates all KPI cards and charts.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Dashboard design, measures and visuals |
| 📄 **CSV** | Source data format |
| 🧮 **DAX** | Measures for Sales, Profit, Quantity and Average Discount |
| 🔧 **Power Query** | Data cleaning and type conversion |
| 🎨 **Custom Theme** | Charcoal background with red accent colour |

---

## 📈 Results & Insights

- ✅ **Balanced category sales** — Technology, Furniture and Office Supplies each contribute roughly one-third of sales (0.49M–0.50M), so no single category dominates revenue.
- 🌍 **West leads on profit** — The West region earns about 0.09M, roughly three times the Central region (0.03M), which is the weakest performer.
- 📱 **Phones are the top seller** — Phones lead all sub-categories at 0.26M in sales, well ahead of Storage (0.18M) and Tables (0.17M).
- 🏷️ **Discounts average ~16 %** — A consistently high average discount is worth monitoring against profit margins.
- ⚠️ **Watch low-margin lines** — Using the full CSV, *Tables*, *Bookcases* and *Supplies* show negative total profit despite meaningful sales, suggesting discounting or cost issues in those sub-categories.

> 📝 **Note:** The KPI figures above are exactly as shown on the dashboard screenshot. Totals calculated from the full raw CSV (≈ 2.30M sales, ≈ 286K profit) are higher, which indicates the dashboard was built on a filtered or partially loaded version of the data (for example, rows dropped by date-format conversion). Verify the data load and date formatting if you need the totals to match the CSV exactly.

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Simple layout with clear, labelled visuals |
| ⚡ **Quick Insights** | KPIs and charts answer key questions in seconds |
| 🎛️ **Interactive** | Slicers let users drill into any region or category |
| 🎨 **Consistent Design** | Dark theme with a single accent colour improves readability |
| 🧪 **Extensible** | Easy to add trends over time, customer segments, state maps or shipping analysis |
| 📚 **Educational** | Demonstrates the full cycle from raw data to a finished dashboard |

---

## 🚀 How to Use

1. **Download** the dataset `Sample - Superstore.csv`.
2. **Open Power BI Desktop** and choose *Get Data → Text/CSV*.
3. **Clean the data** in Power Query (check date and number data types).
4. **Create measures** for Total Sales, Total Profit, Total Quantity and Average Discount.
5. **Add visuals** — four KPI cards, three bar charts and two slicers (Region, Category).
6. **Apply formatting** — dark background, red accent, data labels on all bars.
7. **Interact** — use the slicers to explore performance by Region and Category.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Dhaval Kachiya

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/)

> *"Every dataset has a story — build the dashboard that tells it."*

**📍 Location:** India \
**🛠️ Skills:** Data Visualisation · Power BI · DAX · Data Cleaning · Business Analysis

</div>

---

## 🙏 Acknowledgements

- 📊 [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official Power BI reference
- 🛒 *Sample – Superstore* dataset — Widely used retail dataset for BI practice
- 📖 [Kaggle Learn](https://www.kaggle.com/learn) — Data analysis and visualisation courses
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 05 December, 2026*

</div>
