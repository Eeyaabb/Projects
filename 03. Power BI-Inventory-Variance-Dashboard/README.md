# Inventory Variance & Stock Status Analysis (Power BI)

## Overview
This project consolidate, cleans, and audits physical inventory records across **Food** (241 items) and **Consumables** (142 items) using **Power BI Desktop** (Power Query, Calculated Columns, and DAX mesures) to compute stock variance (`ecart`), classify discrepancy statuses (`Match`, `Shortage`, `Surplus`), and compare operational stock control across both categories.

## Dataset & Scope 
* **Food (`Food`):** 241 items standardized with category tagging (`Category`) and variance status classification (`Match`, `Shortage`, `Surplus`).
* **Consumables (`Consumables`):** 142 items consolidated with variance (`ecart`) tracking and summary reporting.
* **Unified Model & Comparison (`Inventory-Analysis`):** 383 total items combined for overall KPIs (`Total Ecart` = `-14 301.1`, `Shortage count` = `179`, `Match Rate %` = `52.48%`) and side by side category comparison.

---

### 1. Power BI. Cleaning & Merging
* **Description:** Opens **Data Transform** (Power Query) from Poweer BI Desktop, standardizes `Food` and `Consumables` tables, and appends them via **Add requetes as new** (`Table.Combine{Food, Consumables})`) into the unified `Inventory-Analysis` table with **383** total items (`item`, `Stock Qty.`, `Total Conssumption`, `Bal.`, `Category`).

![1. Power BI Cleaning & Merging]((---)

---

### 2. Power BI. Calculated Columns
*

![2. Power BI Calculated Columns](---)

---

### 3. Power BI. DAX Mesures & KPIs
*

![3. Power BI DAX Mesures a KPIs](---)

---

### 4. Power BI Building Visual & Slicers](---)

---

### 5. Power BI Comparison
*

![5. Power BI Comparison](---)
