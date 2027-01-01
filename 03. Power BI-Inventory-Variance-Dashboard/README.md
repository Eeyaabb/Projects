# Inventory Variance & Stock Status Analysis (Power BI)

## Overview
This project consolidate, cleans, and audits physical inventory records across **Food** (241 items) and **Consumables** (142 items) using **Power BI Desktop** (Power Query, Calculated Columns, and DAX mesures) to compute stock variance (`ecart`), classify discrepancy statuses (`Match`, `Shortage`, `Surplus`), and compare operational stock control across both categories.

## Dataset & Scope 
* **Food (`Food`):** 241 items standardized with category tagging (`Category`) and variance status classification (`Match`, `Shortage`, `Surplus`).
* **Consumables (`Consumables`):** 142 items consolidated with variance (`ecart`) tracking and summary reporting.
* **Unified Model & Comparison (`Inventory-Analysis`):** 383 total items combined for overall KPIs
(`Total Ecart = -14 301.1, Shortage count = 179, Match Rate % = 52.48%`)
and side by side category comparison.

---

### 1. Power BI. Cleaning & Merging
* **Description:** Opens **Data Transform** (Power Query) from Power BI Desktop, standardizes `Food` and `Consumables` tables, and appends them via **Add requetes as new** (`Table.Combine{Food, Consumables})`) into the unified `Inventory-Analysis` table with **383** total items (`item`, `Stock Qty.`, `Total Conssumption`, `Bal.`, `Category`).

![1. Power BI Cleaning & Merging](https://github.com/Eeyaabb/Projects/blob/main/03.%20Power%20BI-Inventory-Variance-Dashboard/1.Power%20BI.%20Cleaning%20%26%20Merging%20.png)

---

### 2. Power BI. Calculated Columns
* **Description:** Adds calculated columns in Table View to compute item variance and classify records into `Match`, `Shortage`, or `Surplus` (`condition_status`).

<div align="center">
<table>
<tr>
<td align="center">
Ecart = Inventory-Analysis[Bal.] - (Inventory-Analysis[Stock Qty.] - Inventory-Analysis[Total Consuption])
</td>
</tr>
</table>
</div>

![2. Power BI Calculated Columns](https://github.com/Eeyaabb/Projects/blob/main/03.%20Power%20BI-Inventory-Variance-Dashboard/2.Power%20BI.%20Calculated%20Columns.png)

---

### 3. Power BI. DAX Mesures & KPIs
* **Description:** Creates core DAX measures to track inventory metrics across `Inventory-Analysis`, including `Total Items` (`COUNTROWS`), `Total Ecart` (`SUM` = `-14 301.1`), `Shortage count` (`179`), `Match count`, and `Match Rate %` (`DIVIDE` = `52,48%`).

![3. Power BI DAX Mesures a KPIs](https://github.com/Eeyaabb/Projects/blob/main/03.%20Power%20BI-Inventory-Variance-Dashboard/3.Power%20BI.%20%20DAX%20Mesures%20%26%20KPIs%20.png)

---

### 4. Power BI Building Visual & Slicers
* **Description:** Confugures the report canvas with KPI cards (`Total Ecart`, `Total Items`, `Shortage count`, `Match Rate %`), a `Category` slicer (`Consumables` with `142` items and `Food` with `241` items), a stacked horizontal bar chart `Category` and `condition_status`, and a variance chart by `item`.

![4. Power BI Building Visual & Slicers](https://github.com/Eeyaabb/Projects/blob/main/03.%20Power%20BI-Inventory-Variance-Dashboard/4.Power%20BI.%20Building%20Visual%20%26%20Slices.png)

### 5. Power BI Comparison
* **Description:** Compare `Consumables` (`142` items, `72` Shortage, `47,89%` Match rate) against `Food` (`241` items, `107` Shortage, `55,19%` Match rate) using the `Category` filter to highlight differences in stock alignement and variance across categories.

![5. Power BI Comparison](https://github.com/Eeyaabb/Projects/blob/main/03.%20Power%20BI-Inventory-Variance-Dashboard/5.Power%20BI.%20comparison.png)

--- 

## Key Takeaways
* Net Variance is **`-14 301,1`** across **383** items, with **179** Shortage and a **`52,48`** match rate.
* **Food** (`55,19%`match rate) outperforms **Consumables** (`47,89` match rate) in stock alignment.
* Biggeest deficits hit consumables like `Hogis Bag (big) (pcs)` (`-2,432`), `Tissue Paper` (`-1,114`), and `Hogis Bag (small) (pcs)` (`-1,058`), making **Top 8** SKU tracking the top priority.

---

> ## Tools Used
> 
> [!TIPS]
> **Power BI Desktop & Power Query:** Data cleaning, table appending (`Invetory-Analysis`), Visuals, and Slicers.
> **DAX:** Calculated Columns (`ecart`, `condition_status`) and KPI mesures (`Total Items`, `Total Ecart`, `Shortage count`, `Match count`, `Match rate %`).
> **WPS Office & GitHub:** Spreadsheet inspection and repository documentation.
>
