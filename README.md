# Quick-Commerce Delivery Delay & Inventory Analysis

An end-to-end data analytics project built in **Google Colab (Python & SQL)** to figure out **why 10-minute grocery orders arrive late** and **which products run out of stock most often** across Indian quick-commerce platforms (Zepto, Blinkit, Instamart).

---

## What This Project Answers
1. **Why are orders arriving late?** Is the mini-warehouse (dark store) taking too long to pack the bag, or is the delivery rider stuck in traffic?
2. **How do late deliveries affect customers?** Do customer ratings drop when orders miss their promised delivery time?
3. **When should stores reorder stock?** Which product categories go out of stock most often, and at what stock level should a store reorder so they don't lose sales?

---

## Dataset Used
* **Source:** [Indian Quick Commerce Last Mile Dataset (Kaggle)](https://kaggle.com)
* **Tables Analyzed:**
  * `last_mile_deliveries`: Customer order timestamps, promised vs. actual delivery times, traffic levels, and ratings.
  * `dark_store_locations`: Mini-warehouse locations, packing times, and active rider counts.
  * `quick_commerce_skus`: Product catalog, prices, categories, and out-of-stock flags across cities.
  * `ev_fleet_trips`: Electric scooter trip and battery details.

---

## Step-by-Step Workflow
1. **Data Cleaning (Python / Pandas):**
   * Standardized column names across all 4 tables.
   * Removed duplicate rows and filtered out invalid negative values (such as negative delivery times).
   * Generated a cleaning summary table tracking rows cleaned.
2. **Delivery Delay & Bottleneck Analysis (SQL via DuckDB):**
   * Joined order logs with dark-store data to split total delivery time into **Store Packing Time** vs. **Rider Travel Time**.
   * Ranked dark stores by their late-order percentage and compared customer ratings for **On-Time** vs. **Late** deliveries.
3. **Inventory & Reorder Point Calculation (Python):**
   * Measured out-of-stock rates by city and product category.
   * Calculated a **Reorder Point** (daily demand × supplier wait time + safety buffer) to help stores restock before running out.

---

## Files in This Repository
* `Quick_Commerce_Delivery_Delay_Inventory_Analysis.ipynb` — Full Google Colab notebook with data cleaning, SQL queries, and charts.
* `powerbi_dark_store_delays.csv` — Cleaned store-level late delivery breakdown.
* `powerbi_reorder_points.csv` — Category-level stock-out rates and reorder thresholds.
* `powerbi_cleaning_log.csv` — Summary of duplicates and invalid values cleaned.

---

## Tools Used
* **Python** (`pandas`, `numpy`, `matplotlib`)
* **SQL** (`DuckDB` in-memory analytical SQL)
* **Google Colab** & **KaggleHub**
