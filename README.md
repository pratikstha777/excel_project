# Bike Sales Performance Dashboard

An end-to-end data analytics and business intelligence project built inside Microsoft Excel. This repository showcases a complete raw-data-to-dashboard pipeline, covering automated data cleaning, structural categorical binning, multi-dimensional pivot aggregations, and interactive visual reporting designed to decode consumer demographic purchasing trends.

---

## 📊 Project Overview & Objective

The objective of this project is to analyze a dataset of 1,000 potential customers to identify core demographic, financial, and geographical factors that correlate with bike purchases. By transforming disorganized, abbreviated raw entries into clean structured tables, this model isolates the exact target profiles driving sales performance—equipping stakeholders with clear, data-backed operational insights.

---

## 🗂️ Workbook Architecture & Data Lifecycle

The workflow is cleanly separated across four dedicated worksheets to enforce a structured data lifecycle pipeline (`Raw` → `Clean` → `Aggregate` → `Visualize`):

### 1. `bike_buyers` (Raw Layer)
* **Purpose:** Acts as the immutable data source holding the original, unedited dataset.
* **Content:** Contains 1,000 profile rows mapped across 13 base demographic attributes.
* **Status:** Kept strictly raw to preserve data integrity and establish a reliable fallback restore-point.

### 2. `working_sheet` (Data Transformation & Engineering Layer)
* **Purpose:** Where data scrubbing, normalization, and feature engineering take place.
* **Transformations Executed:**
  * **Standardization:** Replaced raw abbreviations (e.g., `M`/`S` to `Married`/`Single`; `F`/`M` to `Female`/`Male`) using global find-and-replace rules for enhanced chart readability.
  * **Feature Engineering (Age Binning):** Implemented a nested conditional `IF` statement to parse numerical ages into actionable demographic cohorts:
    ```excel
    =IF(Age > 54, "Old", IF(Age >= 31, "Middle Age", "Young"))
    ```
  * **Sorting Optimization:** Standardized inconsistent text strings such as `10+ Miles` to `Miles more than 10` to eliminate default sorting bugs within pivot hierarchies.

### 3. `Pivot_table` (Aggregation & Analytical Layer)
* **Purpose:** Summarizes the clean underlying records into multidimensional matrices to capture customer buying behaviors.
* **Core Metrics Modeled:**
  * **Income Breakdown:** Evaluates `Average Income` segmented concurrently across `Gender` and conversion status (`Purchased Bike: Yes/No`).
  * **Commute Matrix:** Correlates conversion rates against standard structural travel distance brackets.
  * **Age Cohort Distribution:** Cross-tabulates specific purchase volumes across `Young`, `Middle Age`, and `Old` clusters.

### 4. `Dashboard` (Interactive UI / Presentation Layer)
* **Purpose:** Consolidates all metrics into a highly visual executive layout titled **"Bikes Sales Dashboard"**.
* **Features:**
  * Dynamic cluster bar charts and line graphs derived directly from the pivot tables.
  * **Interactive Slicers:** Universal cross-filtering components allowing users to isolate metrics globally by `Region`, `Education Level`, or `Occupation` with a single click.

---

## 🎯 Key Strategic Insights

From the analytical aggregations configured in the `Pivot_table` sheet, several critical business patterns emerge:

* **The Affluence Factor:** Higher disposable income strongly influences a purchase. On average, males who purchased a bike earn **$60,124** (compared to $56,208 for non-buyers), while converting females average **$55,774** (compared to $53,440 for non-buyers).
* **The Commuter Sweet Spot:** Proximity dictates demand. Customers with short commutes between **0–1 Miles** represent the highest volume segment, contributing **200 completed purchases**. Conversion velocity falls off dramatically as commute distances surpass 10 miles.
* **The Target Cohort:** The **"Middle Age" (31–54)** demographic is the primary volume driver for the company, accounting for **380** out of the 481 total bikes sold.

---

## 🛠️ Tech Stack & Tools Used

* **Software:** Microsoft Excel (Office 365)
* **Key Analytical Capabilities:** Nested Logical Formulas (`IF`), Text Regularization, Multi-Field Pivot Table Layouts, Conditional Filter Slicers, and Dynamic Data Charting.

---

## 🚀 How to Explore the Live Interactive File

1. Download or clone this repository to your local machine:
   ```bash
   git clone [https://github.com/your-username/bike-sales-dashboard.git](https://github.com/your-username/bike-sales-dashboard.git)
