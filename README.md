# 🛒 Retail Store Sales Data Cleaning

A data cleaning project on a synthetic retail store sales dataset, focused on exploiting the dataset's structural properties (static per-item pricing) to recover missing values exactly rather than estimating them.

## Dataset

[Dirty Retail Store Sales Dataset (Kaggle)](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning) — 12,575 rows across 8 product categories (200 unique items), each item having a fixed, static price, with intentionally injected missing values.

## Key Insight

Every item has a static price, but the same price ladder (5.0, 6.5, 8.0, ... 41.0) repeats across all 8 categories — so price alone doesn't identify an item, but **`Category + Price` does, with zero ambiguity across all 200 items**. Combined with the verified relationship `Total Spent = Quantity × Price`, this made most missing-value recovery exact rather than estimated.

## Approach

| Missing pattern | Rows | Strategy |
|---|---|---|
| `Item` + `Price Per Unit` missing, `Quantity` & `Total Spent` known | 609 | Calculated exact price (`Total ÷ Quantity`), then recovered the exact item via `Category + Price` lookup |
| `Item` + `Quantity` + `Total Spent` missing, `Price Per Unit` known | 604 | Recovered the exact item via `Category + Price` lookup; `Quantity`/`Total Spent` left missing — no information exists to infer them |
| `Discount Applied` (33.4% missing) | 4,199 | Left as `NaN` — the two known values (True/False) are nearly balanced, so filling with a mode would fabricate a third of the column |
| `Payment Method`, `Location`, `Transaction Date` | 0 missing | No cleaning needed |

## Result

- **`Item` and `Price Per Unit`: 100% complete**, with every recovered value verified exact (not estimated)
- **96.1% overall completeness**
- **0 rows dropped**
- Every fill (or intentional non-fill) decision is documented with its reasoning in the notebook

## Files

- `retail_sales_cleaning.ipynb` — full cleaning notebook with step-by-step explanation
- `retail_store_sales.csv` — original raw dataset
- `retail_sales_cleaned.csv` — cleaned output

## Tools

Python, pandas, NumPy
