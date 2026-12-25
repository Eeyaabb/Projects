# Inventory Discrepancy & Variance Analysis('Food' vs. 'Consumables')

## Overview
This project consolidate, cleans, and audits physical inventory records across **Food** ('All-Food', 241 items) and **Consumables** ('Consumables' 142 items) using **WPS Office** and **canva** to compute stock variance ('Ecart'), classify discrepancy statues, and compare operational control across both domains.

## Dataset & Scope
* **Food ('All-Food'):** 241 items standardized with domain tagging ('Category') and variance status classification ('Match', 'Shortage', 'Surplus').
* **Consumables ('Consumables'):** 143 items consolidated with'Ecart' tracking and summary reporting.
* **Cross-Domain Comparison ('Comparison'):** Side-by-side summary comparing item counts, share percentages, and overall discrepancy rates across both domains.

---

## Step-by-step Workflow, Visuals & Descriptions

### 1. Data Cleaning ('Text & Numeric Cleaning')
* **Description:** Consolidates raw daily consuption and stock reports ('Stock Qty.', 'Total consumption', 'Bal.') and standardizes item descriptions using 'TRIM' so tect and numeric columns are uniform before variance calculation.

![Ecart Calculation]([01-Inventory-Ecart-Analysis/1.Data-Cleaning.png](https://github.com/Eeyaabb/Projects/blob/main/01-Inventory-Ecart-Analysis/1.Data-Cleaning.png)

### 2. Variance Calculation ('Ecart & Status classification)
* **Description:** Compare 'Theoretical-Bal' against 'reported-Bal' to calculate 'Ecart' per item and classifies each record into 'Shortage' ('Ecart < 0'), 'Match' ('Ecart = 0'), or 'Superplus' ('Ecart > 0').

![Data Cleaning][01-Inventory-Ecart-Analysis/2.Ecart.png](https://github.com/Eeyaabb/Projects/blob/main/01-Inventory-Ecart-Analysis/2.Ecart.png)
