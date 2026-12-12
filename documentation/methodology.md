# Methodology

This document explains how the data was prepared, how every metric is calculated, and why the analysis was designed the way it was. Column definitions are in [data_dictionary.md](data_dictionary.md).

## Contents

- [Scope and approach](#scope-and-approach)
- [1. Data preparation](#1-data-preparation)
- [2. Validation](#2-validation)
- [3. Core metrics](#3-core-metrics)
- [4. Analysis methods](#4-analysis-methods)
- [5. Interactive report](#5-interactive-report)
- [6. Design decisions](#6-design-decisions)
- [7. Assumptions and limitations](#7-assumptions-and-limitations)
- [8. Reproducing and refreshing](#8-reproducing-and-refreshing)
- [9. Possible extensions](#9-possible-extensions)

---

## Scope and approach

**Question.** How did manufacturers, brands, product attributes and package sizes contribute to baby care market performance, and what should management investigate further?

**Period.** The growth analysis compares full-year 2022 with full-year 2023. YTD 2024 is held in the dataset and the interactive report but is not used in growth comparisons, because a part-year cannot be compared with a full year.

**Unit of analysis.** Individual products (502 records), aggregated to manufacturer, brand, attribute and package-size level as each question requires.

**Workflow.**

```text
PQ_Source -> Power Query -> Cleaned_Data -> Pivot_Data / Business_Analysis -> Performance_Report / Executive_Summary
```

---

## 1. Data preparation

The source file stores the market as a tree: manufacturer rows, then brand rows, then product rows. Manufacturer and brand rows carry totals of everything beneath them, so the raw table cannot be summed directly.

### Steps (Power Query)

| #   | Step                                                                                                                                                         | Purpose                                                 |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| 1   | Promote a single header row from the multi-row header.                                                                                                       | One clear name per column.                              |
| 2   | Use `Record Type` (`MANUFACTURER`, `BRAND`, `ITEM`) to classify each row.                                                                                    | Identify the level of the hierarchy.                    |
| 3   | Add `Manufacturer` and `Brand` columns with conditional logic: the manufacturer name on `MANUFACTURER` rows, the brand name on `BRAND` rows, null elsewhere. | Capture hierarchy labels as data.                       |
| 4   | Fill Down both columns.                                                                                                                                      | Attach every product to its manufacturer and brand.     |
| 5   | Remove the `(Manufacturer)` suffix from brand labels.                                                                                                        | Clean brand names.                                      |
| 6   | Filter to `Record Type = ITEM`.                                                                                                                              | Keep product-level rows only, avoiding double-counting. |
| 7   | Remove rows where all six sales columns are blank.                                                                                                           | Remove products with no sales information (49 rows).    |
| 8   | Trim and standardize text.                                                                                                                                   | Consistent grouping.                                    |
| 9   | Set data types (text, integer, decimal).                                                                                                                     | Reliable calculation.                                   |
| 10  | Check for duplicate rows and missing descriptive fields.                                                                                                     | Data integrity.                                         |
| 11  | Load to the `cleaned_data` table.                                                                                                                            | Single source for all analysis.                         |

### Treatment of missing values

- **Rows with every sales value blank** are removed, because they cannot contribute to any metric.
- **Rows with some blank values** are kept. A product may legitimately have sales in 2023 but none in 2022 (a launch) or the reverse (a discontinuation); removing it would understate performance.
- **Blanks are not filled or imputed.** They add nothing to sums. The source does not say whether a blank means "no sales" or "not reported", so imputing would invent data.

### Record flow

| Stage                                | Records |
| ------------------------------------ | ------: |
| Source rows                          |     818 |
| Manufacturer rows                    |     107 |
| Brand rows                           |     160 |
| Item rows                            |     551 |
| Items with all sales blank (removed) |      49 |
| **Cleaned products**                 | **502** |

The first source row is a brand-level record (`FreshClean`) with no manufacturer and values larger than the whole market. It sits outside the hierarchy and is not part of the product-level data.

---

## 2. Validation

| Check                                                                                          | Result                                                                         |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Record counts: 551 items minus 49 empty rows equals 502.                                       | Pass                                                                           |
| Cleaned totals equal the sum of the manufacturer-level source rows, for all six sales columns. | Pass, differences under 0.01 thousand, consistent with rounding in the source. |
| No duplicate rows or duplicate product descriptions.                                           | Pass                                                                           |
| No missing `Manufacturer`, `Brand`, `Package Type`, `Product Attributes` or `Package Size`.    | Pass                                                                           |
| Manufacturer totals in `Pivot_Data` match `Cleaned_Data`.                                      | Pass                                                                           |
| Component shares sum to 100% (decomposition, quadrants, market shares).                        | Pass                                                                           |
| No formula errors in the workbook.                                                             | Pass                                                                           |

Because the product rows reconcile to the manufacturer totals, summing the product table does not double-count the aggregate rows.

---

## 3. Core metrics

Throughout, `V` is revenue in thousands of dollars, `Q` is volume in thousands of units, and the subscripts are the years.

### Average selling price

```text
ASP = V / Q          (dollars per unit)
```

ASP is **always recalculated from summed revenue and summed volume** for the group in question. Averaging product-level prices would give small products the same weight as large ones.

### Growth

```text
Revenue growth % = V_2023 / V_2022 - 1
Volume growth %  = Q_2023 / Q_2022 - 1
Price growth %   = ASP_2023 / ASP_2022 - 1
```

Growth is undefined when the 2022 base is zero. The formulas return a blank rather than an error.

### Market share and concentration

```text
Revenue share_i = V_i / V_market        Volume share_i = Q_i / Q_market
Change (pp)     = Share_2023 - Share_2022
CR_n            = sum of the n largest shares
```

Market share is relative to the supplied dataset, not necessarily the whole industry.

### Revenue growth decomposition

Revenue change is split into three effects, using 2022 as the base year:

```text
Volume effect        = ASP_2022 x (Q_2023 - Q_2022)
Average price effect = Q_2022 x (ASP_2023 - ASP_2022)
Interaction effect   = (Q_2023 - Q_2022) x (ASP_2023 - ASP_2022)

Volume + Price + Interaction = V_2023 - V_2022
```

The three parts add up exactly to the revenue change, which is checked in the workbook. Each effect is also shown as a share of the total change.

The "average price effect" mixes genuine price changes with changes in **product mix**: if sales shift toward higher-priced products, ASP rises even if no individual price changed. It should be read as "change in average price", not "price increases".

---

## 4. Analysis methods

### A. Overall market performance

Totals of revenue and volume for 2022 and 2023 are taken from `cleaned_data` with `SUM`. Absolute change, YoY growth and ASP follow the definitions above, then the decomposition.

### B. Manufacturer growth

1. Aggregate revenue and volume by manufacturer for 2022 and 2023.
2. Keep manufacturers with 2022 volume at or above the **minimum threshold** (input cell, default 1,000 thousand units, i.e. one million units). This gives 33 eligible manufacturers.
3. Rank by relative revenue growth and by absolute revenue change using `LET`, `FILTER`, `SORTBY`, `HSTACK`, `CHOOSECOLS` and `TAKE`, so the tables update when the threshold or the data changes.

**Why a threshold.** Without one, tiny manufacturers with near-zero 2022 sales dominate the percentage ranking. **What it costs.** It also excludes manufacturers with no 2022 sales, so new entrants are reported separately (Esburg Health, for example, has $170,665 of 2023 revenue and no 2022 sales).

### C. Product attribute performance

Revenue and volume are summed by `Product Attributes`. For each segment the analysis reports revenue growth, volume growth, average price, share of 2023 revenue and the absolute revenue change, so segments can be compared by both rate and size. Because each product has exactly one attribute, segments do not overlap and their changes sum to the market total.

### D. Market leadership and concentration

Manufacturer revenue and volume shares are calculated for both years, with percentage-point changes. CR3 and CR5 are calculated by revenue and by volume.

**Reading the volume CR5.** A CR5 compares the five largest manufacturers in each year, and those five can differ between years. The workbook's figure of 62.40% (2022) to 58.22% (2023) uses each year's own top five. Holding the 2023 top five fixed gives 61.39% in 2022. Both show manufacturers outside the top five gaining volume share.

### E. Brand and package-size performance

A drop-down selects a brand. The workbook then:

1. Filters `cleaned_data` to that brand (`COUNTIF`, `UNIQUE`, `SUMIFS`).
2. Aggregates revenue and volume by `Package Size` for both years.
3. Calculates growth, ASP, each size's share of 2023 revenue, and each size's contribution to the brand's total revenue change.

Brand names are not unique across manufacturers (six names are shared), so selecting one of those combines records. FRESHMAKER belongs to a single manufacturer and is not affected.

### F. Price-volume relationship

1. Use the same eligible manufacturers as in B (the threshold input is linked).
2. For each, calculate price growth % (change in ASP) and volume growth %.
3. Calculate the **Pearson correlation** with `CORREL` between price growth and volume growth, and **R-squared** as its square.
4. **Sensitivity test:** recalculate without ErusHealth Products, the manufacturer with by far the largest volume growth (+960%).
5. **Quadrant analysis:** classify each manufacturer by the direction of price and volume change.

| Quadrant                | Manufacturers |  Share |
| ----------------------- | ------------: | -----: |
| Price up, volume up     |             5 | 15.15% |
| Price up, volume down   |            14 | 42.42% |
| Price down, volume up   |             8 | 24.24% |
| Price down, volume down |             6 | 18.18% |

The "inverse movement" figure of 66.67% is the sum of the two off-diagonal quadrants (22 of 33).

**Interpretation limits.** The correlation is across 33 manufacturers, which is a small sample. ASP changes include mix. The data has no promotion, cost or competitor-price information. The result describes association only, not price elasticity.

---

## 5. Interactive report

`Performance_Report` presents revenue, volume and ASP by manufacturer for 2022, 2023 and YTD 2024, with year-on-year growth.

- **Source:** a Pivot Table on `cleaned_data`, filtered by four slicers (Package Type, Package Size, Product Attributes, Brand).
- **Retrieval:** `GETPIVOTDATA` looks up each manufacturer by name instead of by cell position, so values stay correct as filters reorder or remove rows.
- **Error handling:** `IFERROR` and `IF` logic return blanks for manufacturers that a filter excludes, rather than `#REF!` errors.
- **Ratios:** ASP and growth are recomputed from the retrieved totals, not retrieved from the Pivot Table.

---

## 6. Design decisions

| Decision                                                                   | Rationale                                                                                    |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| Use product-level rows only.                                               | Manufacturer and brand rows are aggregates; including them would double- or triple-count.    |
| Keep products with partial sales data.                                     | Removing them would discard valid observations and understate launches and discontinuations. |
| Do not impute blanks.                                                      | The meaning of a blank is unknown; imputing would add unsupported numbers.                   |
| Compare 2022 with 2023 only.                                               | They are the only two full years. YTD 2024 is a part-year.                                   |
| Recalculate ratios from totals.                                            | Averages of prices, growth rates or shares are mathematically misleading.                    |
| Decompose with 2022 as the base year, plus an interaction term.            | Gives an exact additive split of the revenue change.                                         |
| Apply a minimum-volume threshold in B and F.                               | Prevents tiny bases from dominating growth rankings and the correlation.                     |
| Show growth in both relative and absolute terms.                           | The fastest-growing manufacturer is not the biggest contributor to revenue growth.           |
| Test the correlation without the largest outlier.                          | A single manufacturer changes r from -0.3715 to -0.1830.                                     |
| Use dynamic arrays and named inputs.                                       | Rankings and brand analysis update without manual editing.                                   |
| Keep source, transformation, analysis and presentation on separate sheets. | Easier to audit and maintain.                                                                |

---

## 7. Assumptions and limitations

**Assumptions**

- The source revenue and volume units are as stated by the coursework (thousands of dollars and thousands of units).
- Blank sales values represent no recorded sales.
- The product category (appears to be baby wipes) and the unit definition are inferred from product descriptions.
- Manufacturers are treated as the names appear in the source.

**Limitations**

- Two comparable years only, so no trend or seasonality analysis is possible.
- Average price reflects product mix as well as pricing.
- No cost, profit, promotion or distribution data.
- Correlation is not causation, and the sample is small.
- Market shares are relative to the dataset's coverage, not the industry.
- Growth rates for small manufacturers rest on small bases.
- Brand names shared across manufacturers are combined in brand-level selections.
- Dynamic array functions require Microsoft 365 or Excel 2021 or later.

---

## 8. Reproducing and refreshing

1. Open the workbook in Microsoft 365 (dynamic arrays are required).
2. To rebuild the cleaned data from the source, open **Data > Queries & Connections**, then refresh the query that loads `cleaned_data`.
3. Use **Data > Refresh All** to update the Pivot Tables and `Performance_Report`.
4. Change the minimum-volume threshold in `Business_Analysis` (section B) to re-rank manufacturers. The threshold in section F is linked to it.
5. Change the brand in the selector (section E) to analyze another brand.

If a dynamic array shows `#SPILL!`, clear the cells it needs to expand into. Space is reserved below each array for this reason.

---

## 9. Possible extensions

- **Like-for-like analysis:** restrict to products sold in both years to separate price changes from launches and discontinuations.
- **Price-volume-mix decomposition:** split the average price effect into true price and mix components at product level.
- **Concentration:** add the Herfindahl-Hirschman Index (HHI) alongside CR3 and CR5.
- **New-entrant analysis:** treat manufacturers with no 2022 sales as their own segment.
- **Independent check:** reproduce the headline figures in Python (pandas) or SQL as a cross-check of the Excel results.
