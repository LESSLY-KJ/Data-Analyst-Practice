# 📈 Power BI DAX & Dashboard Engineering

This directory contains DAX measure libraries, data models, and interactive dashboard files covering the **30 Core DAX Functions** from the Data Analyst Cheat Sheet.

---

## 📑 DAX Curriculum & Architecture

| Tier | Functions Covered | Analytics Purpose |
| :--- | :--- | :--- |
| **01. Aggregations & Row Counting** | `SUM()`, `COUNT()`, `AVERAGE()`, `MIN()`, `MAX()`, `COUNTROWS()` | Foundational KPI measures and scorecard metrics |
| **02. Context Transition & Filtering** | `CALCULATE()` ⭐, `FILTER()`, `ALL()`, `ALLEXCEPT()`, `KEEPFILTERS()` | Overriding visual filters, market share %, total company baselines |
| **03. Data Model Relationships** | `RELATED()`, `RELATEDTABLE()`, `USERELATIONSHIP()` | Pulling dimension attributes across 1-to-many Star Schemas |
| **04. Time Intelligence** | `TOTALYTD()`, `DATESYTD()`, `SAMEPERIODLASTYEAR()`, `DATEADD()` | Year-to-Date revenue, Year-over-Year (YoY) growth tracking |
| **05. Iterators (X-Functions)** | `SUMX()`, `AVERAGEX()`, `RANKX()` | Row-by-row price $\times$ quantity calculations, customer rankings |
| **06. Logic & Quality Handling** | `DIVIDE()` ⭐, `SWITCH()`, `IF()`, `HASONEVALUE()`, `SELECTEDVALUE()`, `ISBLANK()`, `TOPN()`, `CONCATENATEX()` | Safe zero-division handling, dynamic KPI switchers, top customer lists |
