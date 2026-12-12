# Data Dictionary

This document describes every dataset in `Baby_Care_Market_Analysis.xlsx`: the raw source table, the cleaned analytical table, the derived metrics used in the analysis, and the known data-quality issues.

For how the cleaned table was produced and how each metric is calculated, see [methodology.md](methodology.md).

## Contents

- [Units and conventions](#units-and-conventions)
- [Worksheets and tables](#worksheets-and-tables)
- [Cleaned_Data (analytical table)](#cleaned_data-analytical-table)
- [Categorical values](#categorical-values)
- [PQ_Source (raw source table)](#pq_source-raw-source-table)
- [Derived metrics](#derived-metrics)
- [Data quality notes](#data-quality-notes)

---

## Units and conventions

| Item              | Convention                                                                                                                                            |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Revenue ("Value") | Thousands of US dollars. A value of `11,880` is $11.88 million.                                                                                       |
| Volume            | Thousands of units. A value of `470,248` is 470.25 million units.                                                                                     |
| Average price     | Revenue divided by volume. Because both are in thousands, the result is dollars per unit (for example 0.0258 = about 2.6 US cents per unit).          |
| Product category  | Not stated in the source. The product descriptions (for example `W 120 BAG`) suggest baby wipes sold in bag packs.                                    |
| Unit definition   | Not defined in the source. "Unit" is whatever the data provider counted.                                                                              |
| Periods           | `2022` and `2023` are full years. `YTD 24` is year-to-date 2024; the source does not state the cut-off month.                                         |
| Missing values    | Blank cells. In totals they contribute nothing, so they behave like zero. The source does not say whether a blank means "no sales" or "not reported". |
| Company names     | Manufacturer and brand names appear to be anonymized or fictional.                                                                                    |

---

## Worksheets and tables

| Worksheet          | Excel table       | Contents                                           | Header row |
| ------------------ | ----------------- | -------------------------------------------------- | ---------- |
| PQ_Source          | `BabyCare_Source` | Original hierarchical data, 818 records            | 3          |
| Cleaned_Data       | `cleaned_data`    | Product-level analytical table, 502 records        | 3          |
| Pivot_Data         | n/a (Pivot Table) | Revenue and volume summed by manufacturer          | 3          |
| Performance_Report | n/a               | Manufacturer report built with GETPIVOTDATA        | n/a        |
| Business_Analysis  | n/a               | Six analyses (A to F), formulas and dynamic arrays | n/a        |
| Executive_Summary  | n/a               | Dashboard, KPIs and recommendations                | n/a        |

---

## Cleaned_Data (analytical table)

One row per product. 502 rows, 12 columns. No duplicate rows and no duplicate product descriptions.

| #   | Column              | Type    | Distinct | Missing | Description                                                                                                                                                                       |
| --- | ------------------- | ------- | -------: | ------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Product Description | Text    |      502 |       0 | Product name as supplied by the source. Often includes brand, variant, pack size and a retailer or supplier code.                                                                 |
| 2   | Manufacturer        | Text    |       98 |       0 | Company that makes the product. Derived in Power Query from the preceding `MANUFACTURER` row.                                                                                     |
| 3   | Brand               | Text    |      138 |       0 | Brand the product belongs to. Derived in Power Query from the preceding `BRAND` row, with the manufacturer name in brackets removed.                                              |
| 4   | Package Type        | Text    |        2 |       0 | Pack format: `BAGS` or `BOX`.                                                                                                                                                     |
| 5   | Product Attributes  | Text    |        6 |       0 | Product claim or positioning category (see [Categorical values](#categorical-values)).                                                                                            |
| 6   | Package Size        | Integer |       36 |       0 | Number of counted items in the pack. It usually matches the number in the product description (for example `W 120 BAG` has size 120), but not always. Range 10 to 240, median 70. |
| 7   | Value 2022          | Decimal |      414 |      84 | Revenue in 2022, thousands of US dollars.                                                                                                                                         |
| 8   | Value 2023          | Decimal |      378 |     122 | Revenue in 2023, thousands of US dollars.                                                                                                                                         |
| 9   | Value YTD 24        | Decimal |      322 |     177 | Revenue for 2024 year-to-date, thousands of US dollars.                                                                                                                           |
| 10  | Volume 2022         | Decimal |      416 |      83 | Units sold in 2022, thousands of units.                                                                                                                                           |
| 11  | Volume 2023         | Decimal |      378 |     122 | Units sold in 2023, thousands of units.                                                                                                                                           |
| 12  | Volume YTD 24       | Decimal |      323 |     177 | Units sold in 2024 year-to-date, thousands of units.                                                                                                                              |

**Missing-value pattern.** Value and volume are missing together for every product except one: `BABYLINO SENSITIVE ARNIKA&CHAM W10+WIPFI` (Giga S.A.) has a 2022 volume of 0.2349 but no 2022 revenue. By column, 16.7% of 2022 revenue values, 24.3% of 2023 values and 35.3% of YTD 2024 values are blank.

**Totals.** 2022 revenue 11,880.16 and volume 470,248.16; 2023 revenue 12,264.85 and volume 475,047.06; YTD 2024 revenue 6,590.05 and volume 239,949.40 (all in thousands).

---

## Categorical values

### Product Attributes

| Value                                  | Records | Notes                                                                                                                                         |
| -------------------------------------- | ------: | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `PH BALANCED`                          |     162 | Largest segment, 48.94% of 2023 revenue.                                                                                                      |
| `ALCOHOL FREE`                         |     133 | Fastest-growing segment, +21.16% revenue.                                                                                                     |
| `WITHOUT EXTRA PROTECTCARE INDICATION` |     101 | Products with no special claim. The label is spelled `PROTECTCARE` in the source; the README refers to it as "Without Extra Protection/Care". |
| `SENSITIVE`                            |      77 | +13.77% revenue.                                                                                                                              |
| `HYPOALLERGENIC`                       |      15 | -38.24% revenue.                                                                                                                              |
| `ALCOHOL FREE & HYPOALLERGENIC`        |      14 | -44.99% revenue.                                                                                                                              |

A product belongs to exactly one attribute category, so the combined "Alcohol Free & Hypoallergenic" category is separate from the two individual categories. Segment totals therefore do not overlap.

### Package Type

| Value  | Records |
| ------ | ------: |
| `BAGS` |     500 |
| `BOX`  |       2 |

Because 99.6% of records are `BAGS`, the Package Type slicer has little effect.

### Package Size

36 distinct sizes from 10 to 240. The most common are 72 (108 products), 120 (68), 64 (45), 56 (41) and 52 (29).

---

## PQ_Source (raw source table)

The original data, loaded unchanged into Power Query. 818 records and 11 columns, with a title in row 1 and column headers in row 3.

| #       | Column                                  | Description                                                                             |
| ------- | --------------------------------------- | --------------------------------------------------------------------------------------- |
| 1       | Product Description                     | Holds a manufacturer name, a brand label or a product name, depending on `Record Type`. |
| 2       | Record Type                             | `MANUFACTURER` (107 rows), `BRAND` (160 rows) or `ITEM` (551 rows).                     |
| 3       | Package Type                            | Populated on `ITEM` rows only.                                                          |
| 4       | Product Attributes                      | Populated on `ITEM` rows only.                                                          |
| 5       | Package Size                            | Populated on `ITEM` rows only.                                                          |
| 6 to 8  | Value 2022, Value 2023, Value YTD 24    | Revenue, thousands of US dollars.                                                       |
| 9 to 11 | Volume 2022, Volume 2023, Volume YTD 24 | Volume, thousands of units.                                                             |

### How the hierarchy is laid out

Rows are ordered as a tree. A `MANUFACTURER` row is followed by its `BRAND` rows, and each `BRAND` row is followed by its `ITEM` rows. Brand rows are labelled `BRAND NAME (Manufacturer Name)`. Manufacturer and brand rows hold the totals of everything beneath them, so summing all rows would count the same sales two or three times.

```text
MANUFACTURER   Nova Garbagnate                         <- total for the manufacturer
  BRAND        BABY 2000 (Nova Garbagnate)             <- total for the brand
    ITEM       BABY2000 CAMOMILLA W 20 BAG ABA SRL     <- product record kept in Cleaned_Data
```

### Unattached brand row

The first data row is a `BRAND` record named `FreshClean` with no manufacturer above it. Its 2022 revenue (31,416) and volume (1,194,608) are larger than the combined total of all manufacturers (11,880 and 470,248). It sits outside the manufacturer hierarchy and is not part of the cleaned data.

---

## Derived metrics

These are calculated in `Business_Analysis` and `Performance_Report`; they are not columns in `Cleaned_Data`. Full formulas are in [methodology.md](methodology.md).

| Metric                    | Definition                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Average price (ASP)       | Total revenue divided by total volume, for any grouping. Always recalculated from summed values, never averaged across rows. |
| Revenue / volume growth % | `Value 2023 / Value 2022 - 1` (and the same for volume).                                                                     |
| Price growth %            | `ASP 2023 / ASP 2022 - 1`.                                                                                                   |
| Revenue change            | `Value 2023 - Value 2022`, in thousands of dollars.                                                                          |
| Volume market share       | A manufacturer's volume divided by total market volume, per year.                                                            |
| Revenue market share      | A manufacturer's revenue divided by total market revenue, per year.                                                          |
| Percentage-point change   | Share in 2023 minus share in 2022.                                                                                           |
| CR3 / CR5                 | Combined market share of the three or five largest manufacturers (concentration ratio), by revenue or by volume.             |
| Volume effect             | `ASP 2022 x (Volume 2023 - Volume 2022)`. Revenue change due to selling more or fewer units.                                 |
| Average price effect      | `Volume 2022 x (ASP 2023 - ASP 2022)`. Revenue change due to a change in average price, including product mix.               |
| Interaction effect        | `(Volume 2023 - Volume 2022) x (ASP 2023 - ASP 2022)`. The overlap of the two changes.                                       |
| Eligible manufacturer     | A manufacturer with 2022 volume at or above the minimum threshold (default 1,000 thousand units, i.e. one million units).    |
| Pearson correlation (r)   | Correlation between price growth % and volume growth % across eligible manufacturers.                                        |
| R-squared                 | `r` squared, the share of variation in volume growth linearly associated with price growth.                                  |
| Price-volume quadrant     | Each manufacturer's combination of price direction (up or down) and volume direction (up or down).                           |

---

## Data quality notes

| #   | Issue                                                                                                             | Impact                                                                                                     | Handling                                                       |
| --- | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1   | 49 `ITEM` rows have all six sales metrics blank.                                                                  | No sales information.                                                                                      | Removed (551 to 502 products).                                 |
| 2   | 84 to 177 blank values per sales column among the kept products.                                                  | Products sold in only some periods.                                                                        | Kept. Blanks add nothing to totals.                            |
| 3   | One product has 2022 volume but no 2022 revenue.                                                                  | Affects only a tiny amount of volume (0.2349 thousand units).                                              | Kept and documented.                                           |
| 4   | 9 of 107 manufacturers disappear after cleaning.                                                                  | They had no usable product records.                                                                        | Excluded with their products.                                  |
| 5   | 18 manufacturers have no 2022 sales.                                                                              | Growth rates are undefined or very large, and the eligibility threshold excludes them from the rankings.   | Reported separately as new entrants.                           |
| 6   | The unattached `FreshClean` brand row (see above).                                                                | Its revenue alone is about 2.6 times the whole market's, so it would distort any total it was included in. | Excluded as a brand-level aggregate.                           |
| 7   | Six brand names are used by more than one manufacturer: `BABY CARE`, `BEBECAN`, `FRESH`, `HAPPY`, `PUFY`, `PURE`. | Brand-level selections combine records from both manufacturers.                                            | Documented; analysis at brand level is read with this in mind. |
| 8   | Attribute label `WITHOUT EXTRA PROTECTCARE INDICATION` has a spelling error in the source.                        | Cosmetic.                                                                                                  | Can be standardized in Power Query.                            |
| 9   | Four product descriptions contain stray characters (for example `&&&` in `BABY CREMA PH5.5 W 3X15/1FR BAG &&&`).  | Cosmetic.                                                                                                  | Can be removed in Power Query.                                 |
| 10  | At least one manufacturer name combines two names (`Moratex Group / Tobi MegaGroup LTD`).                         | May represent a joint entity or a data-entry merge.                                                        | Treated as a single manufacturer, as in the source.            |
| 11  | Product category, unit definition and the YTD 2024 cut-off are not stated.                                        | Affects interpretation of prices and YTD comparisons.                                                      | Stated as assumptions in the README.                           |
