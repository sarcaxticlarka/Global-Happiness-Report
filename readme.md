# 🌍 Global Happiness Report Dashboard (Tableau)

---
![alt text](image-1.png)

## 📌 1. Project Overview

The **Global Happiness Dashboard** is an interactive data visualization project built using **Tableau**, based on the World Happiness Report dataset.

This dashboard is designed to analyze and interpret **global happiness levels across countries**, and identify the **key socio-economic factors** that influence happiness.

It transforms raw data into meaningful insights, enabling users to explore:

* Global patterns
* Country-wise comparisons
* Factor-level impact on happiness

---

## 🎯 2. Problem Statement

Understanding happiness at a global scale is complex because it depends on multiple dimensions such as:

* Economic conditions
* Social support systems
* Health and life expectancy
* Personal freedom

👉 The challenge:
To **combine all these variables into a single analytical view** that is easy to interpret.

---

## 🎯 3. Objectives

* Analyze global happiness distribution
* Identify top and bottom performing countries
* Study correlation between GDP and happiness
* Understand contribution of key factors
* Detect patterns, clusters, and outliers
* Build an intuitive and interactive dashboard

---

## 📂 4. Dataset Description

The dataset contains country-level indicators from the World Happiness Report.

### 🔹 Key Columns:

| Column                       | Description          |
| ---------------------------- | -------------------- |
| Country name                 | Country identifier   |
| Ladder score                 | Happiness score      |
| Log GDP per capita           | Economic indicator   |
| Social support               | Social relationships |
| Healthy life expectancy      | Health indicator     |
| Freedom to make life choices | Personal freedom     |
| Generosity                   | Social behavior      |
| Perceptions of corruption    | Governance quality   |
| Dystopia + residual          | Unexplained variance |

---

## 🧹 5. Data Cleaning & Preparation (VERY IMPORTANT)

Data preprocessing was done inside Tableau using calculated fields.

---

### 🔹 5.1 Handling Missing Values

Created cleaned fields using:

```sql
IFNULL([Original Field], 0)
```

Example:

```sql
IFNULL([Log GDP per capita], 0)
```

---

### ✅ Why?

* Prevents errors in aggregation (AVG, SUM)
* Ensures charts don’t break
* Maintains consistency across visuals

---

### 🔹 5.2 Created Clean Fields

| Clean Field           | Purpose            |
| --------------------- | ------------------ |
| GDPClean              | Clean GDP values   |
| Social Support Clean  | Remove nulls       |
| Happiness Score Clean | Core metric        |
| Freedom Clean         | Clean freedom data |
| Life Expectancy Clean | Health metric      |

---

### 🔹 5.3 Data Type Corrections

* Measures → Numeric fields (GDP, Score, etc.)
* Dimensions → Country name

---

### 🔹 5.4 Aggregation Standardization

* Used **AVG** instead of SUM for:

  * Happiness Score
  * GDP
  * Social Support

👉 **Why AVG?**
Because each country has one value — SUM would distort results.

---

## 📊 6. KPI Design & Logic

KPIs are used to provide **high-level summary insights**.

---

### 🟢 KPI 1: Total Countries

```text
COUNTD(Country name)
```

👉 Shows dataset coverage

---

### 🟢 KPI 2: Avg Happiness Score

```text
AVG(Happiness Score Clean)
```

👉 Represents global happiness level

---

### 🟢 KPI 3: Happiest Country

* Top 1 country (descending)

👉 Identifies global leader

---

### 🟢 KPI 4: Saddest Country

* Bottom 1 country (ascending)

👉 Highlights weakest performer

---

### 🟢 KPI 5–8: Supporting Metrics

* Avg GDP
* Avg Social Support
* Avg Life Expectancy
* Avg Freedom

👉 These explain **WHY happiness changes**

---

## 📈 7. Dashboard Visualizations (Detailed)

---

### 🌍 7.1 World Map

**Type:** Filled Map
**Color:** Gradient (Low → High happiness)

👉 Purpose:

* Geographic distribution of happiness

👉 Insight:

* Europe & developed regions → higher happiness
* Africa → lower scores

---

### 🏆 7.2 Top 10 Happiest Countries

**Type:** Horizontal Bar Chart
**Sort:** Descending

👉 Purpose:

* Identify best-performing countries

👉 Insight:

* Nordic countries dominate

---

### 😞 7.3 Bottom 10 Countries

**Type:** Horizontal Bar Chart

👉 Purpose:

* Identify struggling nations

👉 Insight:

* Economic instability affects happiness

---

### 📉 7.4 GDP vs Happiness (Scatter Plot)

**Type:** Scatter Plot

👉 Fields:

* X → GDPClean
* Y → Happiness Score

👉 Insight:

* Strong positive correlation
* Higher GDP → higher happiness

---

### 📊 7.5 Factor Contribution

**Type:** Stacked Bar Chart

👉 Shows contribution of:

* GDP
* Social Support
* Life Expectancy
* Freedom

👉 Insight:

* Social support is equally important as GDP

---

### 📦 7.6 Distribution (Histogram)

👉 Shows:

* Frequency of happiness scores

👉 Insight:

* Most countries fall between 4–7

---

### 📉 7.7 Box Plot (Outliers & Spread)

👉 Shows:

* Median
* Quartiles
* Outliers

👉 Insight:

* Few extreme low-scoring countries
* Majority are clustered

---

## 🎨 8. Dashboard Design & UX

---

### 🔹 Layout Strategy

```text
Header → KPIs → Map → Rankings → Analysis → Distribution
```

---

### 🔹 Design Principles Used

* Visual hierarchy
* Consistent spacing
* Minimal clutter
* Logical storytelling

---

### 🔹 Color Strategy

* Green → Positive (Happiness)
* Light background → Clean readability
* Gradient → Data intensity

---

## 📌 9. Key Insights & Findings

* GDP has strong influence on happiness
* Social support is equally critical
* Developed countries rank higher
* Majority of countries are moderately happy
* Outliers exist but are limited

---

 
## ⚙️ 11. Tools & Technologies

* Tableau (Visualization)
* Calculated Fields (Data Cleaning)
* Dashboard Design Techniques

---

## 📷 12. Dashboard Preview

 ![alt text](image.png)

---

## 📌 13. Conclusion

This project demonstrates how raw data can be transformed into **meaningful insights** using visualization.

It highlights that happiness is not just economic — it is a combination of:

* Wealth
* Social support
* Health
* Freedom

---

## ⭐ Support

If you like this project:

* ⭐ Star the repo
* Share feedback
* Connect on LinkedIn

---
