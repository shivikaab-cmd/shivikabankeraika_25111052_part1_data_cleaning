# Data Cleaning Log

## 1. List of Issues Found

- Missing values in region, ship_mode, and discount fields.
- Duplicate records detected.
- Duplicate order IDs with conflicting information detected.
- Negative discount values found.
- Excessively high discount values found.
- Ship dates occurring before order dates.
- Sales values not matching expected calculations.
- Profit values not matching expected calculations.

## 2. Cleaning Actions Performed

- Replaced missing region values with "Unknown".
- Replaced missing ship_mode values with "Unknown".
- Replaced missing discount values with 0 where appropriate.
- Created duplicate_row_flag to identify exact duplicate rows.
- Created duplicate_orderid_flag to identify duplicate order IDs.
- Flagged negative and high discount records.
- Standardized date fields and validated date sequence.
- Recalculated sales using quantity, unit_price, and cleaned_discount.
- Recalculated profit using calculated_sales and cost.
- Created data quality flags for review and reporting.

## 3. Business Rules Applied

- Missing region values were replaced with "Unknown".
- Missing ship_mode values were replaced with "Unknown".
- Missing discounts were treated as 0 when other sales information was valid.
- Discounts below 0 were flagged as Negative Discount.
- Discounts above the defined threshold were flagged as High Discount.
- Ship date must be on or after order date.
- Calculated sales = quantity × unit_price × (1 - cleaned_discount).
- Calculated profit = calculated_sales - cost.

## 4. Assumptions Made

- Unknown values are acceptable replacements for missing region and ship_mode fields.
- Missing discount values imply no discount when sufficient sales information exists.
- Duplicate records should be flagged rather than deleted.
- Original sales and profit values may contain calculation errors and therefore require validation.

## 5. Records Removed

- No records were permanently removed from the dataset.

## 6. Records Flagged

- Records with invalid discounts were flagged.
- Records with invalid shipping dates were flagged.
- Duplicate records were flagged.
- Records with sales or profit mismatches were flagged.
- Records failing business rule validation were marked in the data_quality_flag column.

## 7. Limitations

- Flagged records may require manual review.
- Business rule thresholds were based on assignment requirements.
- Data quality checks were limited to the fields provided in the dataset.
- External validation of customer, product, and transaction information was not available.

## 8. Final Dataset Summary

- Total records processed: 932
- Missing values were handled according to business rules.
- Duplicate rows and duplicate order IDs were identified and flagged.
- Invalid discounts and date issues were flagged for review.
- Sales and profit values were recalculated and validated.
- Data quality indicators were added to support reporting and analysis.
- The cleaned dataset was prepared for further analysis and dashboard creation.