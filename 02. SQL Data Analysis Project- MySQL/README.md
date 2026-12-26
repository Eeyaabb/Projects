# Inventory Variance & Cross-Category Analysis (MYSQL)
## Overview
Inventory variance analysis for **Food** (`food-raw.csv`) and **Consumables** (`consumables-raw.csv`) migrated into **MySQL** (`Inventory_ Analysis`) to clean raw columns, calculate stock discrepancies (`ecart`), classify status (`Match`, `Shortage`, `Surplus`), and compare both categories.

## Calculation Logic & Status Rules
- **Variance (`Ecart`):**

<div align="center">
 <table>
 <tr>
  <td align="center">
$$\fcolorbox{#2f81f7}{#f0f4ff}{$\mathit{Ecart} = \mathit{bal}_{qty}-(\mathit{stock}_{qty} - \mathit{consumption}_{qty})$}$$
  </td>
  </tr>
</table>
</div>

- **Condition Status (`condition_status`):**
 - `Match`: `ecart=0`
 - `Shortage`: `ecart<0`
 -  `Surplus`: `ecart>0`

## Step by step Workflow

### Step 1: Show the Real Values in Columns
Inspected raw columns (`MyUnknownColumn_[X]`) in `food-raw.csv` and `consumables-raw.csv` to map item names and monthly quantities (`Stock Qty.`, `Total Consumption`, `Bal.`).

![MySQL Workbench Showing raw columns and sample values from food-raw.csv and consumables-raw.csv](https://github.com/Eeyaabb/Projects/blob/main/02.%20SQL%20Data%20Analysis%20Project-%20MySQL/1.SQL.real-value.png))

### Step 2: Data Cleaning (`TRIM`, `REPLACE`, and `CAST`)
Cleaned text and numeric columns in `food_cleaned` and `consumables_cleaned` using `TRIM`, `REPLACE`, (comma to dot), and `CAST` to `DECIMAL(12,3)`.

![Data Cleaning view food_cleaned and consumables_cleaned with TRIM, REPLACE, and CAST](https://github.com/Eeyaabb/Projects/blob/main/02.%20SQL%20Data%20Analysis%20Project-%20MySQL/2.SQL.data-cleaning.png)

### Step 3: `Ecart` Calculation & Status Summary
Calculated `ecart`, assigned `Match`, or `Shortage`, or `Surplus`, and summarized otem counts and net variance.

![Variance Calculation Ecart, condition_status, and summary counts for food_ecart_condition](https://github.com/Eeyaabb/Projects/blob/main/02.%20SQL%20Data%20Analysis%20Project-%20MySQL/3.SQL.ecart.png)

### Step 4: Null_Safe variance & Conditional Status
Hand missing values with `COALESCE(..., 0)` and compared `food-ecart_condition` and `consumables_ecart_condition`.

![Null_safe ecart and status comparison between food_ecart_condition and consumables_ecart_condition](https://github.com/Eeyaabb/Projects/blob/main/02.%20SQL%20Data%20Analysis%20Project-%20MySQL/4.SQL.conditional-formatting.png)

### Step 5: Cross_Category Comparison (`inventory_cross_comaprison`)
Combined `food` and `consumables` via `UNION ALL` to compare `item_count`, `total_ecart`, and `total_abs_ecart`.

![Cross_category comparison table from inventory_cross_comparison for Food and Consumables](https://github.com/Eeyaabb/Projects/blob/main/02.%20SQL%20Data%20Analysis%20Project-%20MySQL/5.SQL.comparison.png)

## Key Takeaways
- **Shortage acoounts for the large discrepancy in both categories:** `consumables` show `-8133.100` across 72 shortage items, comparred to `6169.200` across 150 shortage items in `food`.
- **Matched vs. Surplus items:** `food` has 135 matched items and 1 surplus (`+0.200`), while `consumables` has 68 matched items and 2 surplus (`+1.000`).

## Tools Used
- **MySQL & MySQL Workbench**
- **Canva & Github Markdown**
