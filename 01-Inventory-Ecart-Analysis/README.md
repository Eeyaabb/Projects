# Inventory Discrepancy & Variance Analysis(`Food` vs. `Consumables`)

## Overview
This project consolidate, cleans, and audits physical inventory records across **Food** (`All-Food`, 241 items) and **Consumables** (`Consumables` 142 items) using **WPS Office** and **canva** to compute stock variance (`Ecart`), classify discrepancy statues, and compare operational control across both domains.

## Dataset & Scope
* **Food (`All-Food`):** 241 items standardized with domain tagging (`Category`) and variance status classification (`Match`, `Shortage`, `Surplus`).
* **Consumables (`Consumables`):** 142 items consolidated with `Ecart` tracking and summary reporting.
* **Cross-Domain Comparison (`Comparison`):** Side-by-side summary comparing item counts, share percentages, and overall discrepancy rates across both domains.

---

## Step-by-step Workflow, Visuals & Descriptions

### 1. Data Cleaning (`Text & Numeric Cleaning`)
* **Description:** Consolidates raw daily consuption and stock reports (`Stock Qty.`, `Total consumption`, `Bal.`) and standardizes item descriptions using `TRIM` so tect and numeric columns are uniform before variance calculation.

![Ecart Calculation](https://github.com/Eeyaabb/Projects/blob/main/01-Inventory-Ecart-Analysis/1.Data-Cleaning.png)

### 2. Variance Calculation (`Ecart & Status classification`)
* **Description:** Compare `Theoretical-Bal` against `Reported-Bal` to calculate `Ecart` per item and classifies each record into `Shortage` (`Ecart < 0`), `Match` (`Ecart = 0`), or `Superplus` (`Ecart > 0`).

![Data Cleaning](https://github.com/Eeyaabb/Projects/blob/main/01-Inventory-Ecart-Analysis/2.Ecart.png)

### 3. Conditional Formatting & domain view (`All-Food` vs. `consumables`)
* **Description:** Presents the `All-Food` (241 items, 92.12% descrepancy rate) and `Consumables` (142 items, 7.75% descrepancy rate) sheets with `Category` tags, Color-coded status rules (`Conditional Formatting`) and `Ecart status Summary` blocks.

![Conditional Formatting](https://github.com/Eeyaabb/Projects/blob/main/01-Inventory-Ecart-Analysis/3.Conditional-Formatting.png)

### 4. Cross-Domain Comparison (`Comparison`)
* **Description:** Side-by-side comparison table contrasting `Food` and `consumables` across `Match`, `Shortage`, `Superplus`, `Total Items`, and `Descrepancy Rate %`.

| Metric | Food Count | % Food | Consumables Count | % Consumables |
| :--- | :--- | :--- | :--- | :--- |
| **Match** | 19 | 7.88% | 131 | 92.25% |
| **Shortage** | 113 | 46.89% | 11 | 7.75% |
| **Surplus** | 109 | 45.23% | 0 | 0.00% |
| **Total Items** | **241** | **100.00%** | **142** % | **100.00%** |
| **Discrepancy Rate %** | **92.12%** | - | **7.75%** | - |

![Comparison Summary](https://github.com/Eeyaabb/Projects/blob/main/01-Inventory-Ecart-Analysis/4.Comparison.png)

---

## Key Analytical Interpretation
> [!NOTE]
> 
> * **High Two-Sided Variance in Food (92.12% Discrepancy):** Out of **241** food items, *222* items show variance-split almost evenly beteen **Shortage**(**113** items / **46.89%**) and **Surplus** (**109** items / **45.23%**), with only **19** items (**7.88%**) matching. This two-sided variance points to high daily movement, portioning/consuption logging gaps, or count cutoff timing differences.
> * **Strong Stock Aligment in Consumables (7.75% Discrepancy):** Out of **142** consumables items, **131** items (**92.25%**) are a **Match**, **11** items (**7.75%**) are a **Shortage**, and **0** items (**0.00%**) are a **Surplus**. Consumables show control overall, with discrerpancies limited solely to Shortages.
> * **Actionables Follow-Up:** Audit high-variance `Food` items first (reviewing usage tracking, portioning rules, and count cutoff), while checking recorder points and count accuracy for th **11** `Consumables` items in Shortage .
>
