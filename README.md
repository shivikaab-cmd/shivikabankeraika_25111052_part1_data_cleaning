# Name: Shivika Bankeraika
# Student ID: bitsom_ba_25111052

# Part 1: Data Cleaning and Pivot Analysis Report

## Student Information

**Name:** Shivika Bankeraika  
**Student ID:** bitsom_ba_25111052

---

# 1. Problem Summary

The objective of this assignment was to clean, validate, and analyze a sales dataset containing customer orders. The dataset contained multiple data quality issues including missing values, duplicate records, invalid discount values, date inconsistencies, and sales/profit calculation mismatches.

The goal was to improve data quality, apply business rules, create a cleaned dataset, generate data quality reports, and prepare pivot summaries for business analysis.

---

# 2. Dataset Description

The dataset contains order-level sales transactions with information related to:

- Order details
- Customer details
- Region and location information
- Product category and sub-category
- Sales and profit metrics
- Discount information
- Shipping information
- Payment and order status

Files used:

- `data/raw_orders.xlsx`
- `data/cleaned_orders.xlsx`

Total records analyzed: **932**

---

# 3. Tools Used

- Microsoft Excel
- Excel Pivot Tables
- Excel Formulas
- Visual Studio Code (VS Code)
- Markdown (.md)

---

# 4. Cleaning Steps Performed

### Missing Value Handling

- Missing Region values were replaced with "Unknown".
- Missing Ship Mode values were replaced with "Unknown".
- Missing Discount values were replaced with 0 where appropriate.

### Duplicate Analysis

- Exact duplicate records were identified.
- Duplicate Order IDs with conflicting information were flagged for review.
- Duplicate indicators were added.

### Discount Validation

- Discount values outside the valid range (0–1) were flagged.
- Invalid discount records were excluded from calculations.

### Date Validation

- Date formats were standardized.
- Records where ship_date occurred before order_date were flagged as Invalid Shipping Date.
- Shipping delay days were calculated.

### Sales and Profit Validation

- Sales were recalculated using:

  calculated_sales = quantity × unit_price × (1 - cleaned_discount)

- Profit was recalculated using:

  calculated_profit = calculated_sales - cost

- Mismatches were identified and flagged.

### Final Data Quality Classification

Records were classified as:

- Clean
- Invalid

based on all validation checks.

---

# 5. Business Rules Applied

### Missing Values

- Missing Region → "Unknown"
- Missing Ship Mode → "Unknown"
- Missing Discount → 0

### Discount Validation

Valid Discount:

0 ≤ Discount ≤ 1

Invalid Discount:

Discount < 0 or Discount > 1

### Date Validation

Valid:

ship_date ≥ order_date

Invalid:

ship_date < order_date

### Sales Calculation

calculated_sales = quantity × unit_price × (1 - cleaned_discount)

### Profit Calculation

calculated_profit = calculated_sales - cost

### Duplicate Handling

- Exact duplicates identified.
- Duplicate Order IDs flagged for review.
- No records were physically deleted.

---

# 6. Summary of Data Quality Issues Found

| Issue Type | Count |
|------------|-------|
| Missing Region Values | 26 |
| Missing Ship Mode Values | 22 |
| Missing Discount Values | 18 |
| Total Missing Values | 66 |
| Exact Duplicate Rows | 20 |
| Duplicate Order IDs | 63 |
| Invalid Shipping Dates | 94 |
| Sales Mismatches | 85 |
| Profit Mismatches | 87 |

---

# 7. Summary of Final Pivot Reports

### Sales and Profit by Region

Provides total sales and profit generated across different regions.

### Sales and Profit by Category and Sub-Category

Provides detailed category-level and sub-category-level sales and profitability analysis.

### Order Count by Ship Mode

Shows the distribution of orders across shipping methods.

### Profit Margin by Customer Segment

Analyzes profitability across customer segments.

### Refunded/Cancelled Orders by Region

Shows operational performance and order status trends by region.

### Monthly Sales Trend

Displays monthly sales performance and seasonal trends.

---

# 8. Key Business Insights

### Regional Performance

- South region generated the highest sales.
- East region generated the highest profit.

### Product Performance

- Technology category generated the highest sales and profit.
- Furniture and Office Supplies followed closely.

### Customer Segment Performance

- Consumer segment achieved the highest average profit margin.
- All customer segments maintained profit margins above 30%.

### Shipping Trends

- Standard Class accounted for the highest number of orders.
- Unknown Ship Mode records were minimal after cleaning.

### Operational Insights

- Several cancelled and returned orders were identified across regions.
- Data quality issues primarily originated from discount and date inconsistencies.

---

# 9. Assumptions and Limitations

## Assumptions

- Missing Region values were assumed as "Unknown".
- Missing Ship Mode values were assumed as "Unknown".
- Missing Discount values were assumed as 0.
- Business rules provided in the assignment were treated as valid.

## Limitations

- Duplicate Order IDs were flagged but not removed.
- No external data source was used for verification.
- Sales and profit validation depended on available fields.
- Some flagged records may require manual business review.

---

# 10. Screenshots Included

The following screenshots are included in the `screenshots` folder:

### raw_data_preview.png

Shows the original dataset before cleaning.

### cleaned_data_preview.png

Shows the cleaned dataset with additional calculated and validation columns.

### pivot_summary_1.png

Sales and Profit by Region Pivot Table.

### pivot_summary_2.png

Monthly Sales Trend Pivot Table.

---

# Project Structure

part1_data_cleaning/

├── data/
│   ├── raw_orders.xlsx
│   └── cleaned_orders.xlsx
│
├── outputs/
│   ├── data_quality_report.xlsx
│   ├── pivot_summary.xlsx
│   └── cleaning_log.md
│
├── screenshots/
│   ├── raw_data_preview.png
│   ├── cleaned_data_preview.png
│   ├── pivot_summary_1.png
│   └── pivot_summary_2.png
│
└── README.md

---
