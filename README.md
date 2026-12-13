# Baby Care Market Intelligence & Manufacturer Performance Analysis

**An end-to-end market intelligence and commercial performance analysis built with Microsoft Excel and Power Query.**

`Microsoft Excel` `Power Query` `ETL` `Data Cleaning` `Pivot Tables` `GETPIVOTDATA` `Dynamic Arrays` `Business Intelligence` `Statistical Analysis` `Data Visualization` `Dashboarding` `Market Analysis`

**Project type:** Personal learning / portfolio project

![Executive Summary Dashboard](images/executive_summary.png)

---

## Contents

- [Key Findings](#key-findings)
- [Project Overview](#project-overview)
- [Data](#data)
- [Tools and Technologies](#tools-and-technologies)
- [Project Architecture](#project-architecture)
- [Data Preparation and Validation](#data-preparation-and-validation)
- [Interactive Performance Report](#interactive-performance-report)
- [Business Analysis](#business-analysis)
- [Key Challenges and Solutions](#key-challenges-and-solutions)
- [Recommendations](#recommendations)
- [Limitations](#limitations)
- [What I Learned](#what-i-learned)
- [How to Use the Workbook](#how-to-use-the-workbook)
- [Repository Structure](#repository-structure)
- [Acknowledgements](#acknowledgements)

---

## Key Findings

Comparison of full-year 2022 and 2023 across 502 product records and 98 manufacturers.

| #   | Finding                                                                              | Evidence                                                                                                                                 |
| --- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Market revenue grew faster than volume, so price (and mix) drove most of the growth. | Revenue +3.24%, volume +1.02%, average price +2.20%. The price effect accounts for 67.79% of the $384,689 revenue increase.              |
| 2   | Alcohol Free is the standout product segment.                                        | +21.16% revenue growth, +$481,745 in additional revenue, which exceeds the whole market's net growth of $384,689.                        |
| 3   | The largest market is stable, but growth came from elsewhere.                        | VigaLife holds 26.86% of 2023 volume. Proctor & Wager added the most revenue (+$283,164).                                                |
| 4   | Concentration is easing.                                                             | The top five manufacturers' combined volume share fell from 62.40% to 58.22% (each year's own top five). Revenue CR5 in 2023 was 60.25%. |
| 5   | One brand depends heavily on one package size.                                       | FRESHMAKER earns 89.94% of its revenue from size 120, which accounts for 80.92% of the brand's revenue decline.                          |
| 6   | The price-volume relationship is fragile.                                            | Correlation is -0.3715 across 33 manufacturers, but weakens to -0.1830 when one outlier (ErusHealth Products) is removed.                |

---

## Project Overview

This project analyzes the performance of manufacturers, brands and product segments within a baby care FMCG market dataset.

The objective was to transform hierarchical sales data into a structured analytical dataset, build an interactive manufacturer performance report, investigate commercial performance, and communicate recommendations through an executive dashboard.

The project goes beyond a conventional Pivot Table exercise by adding repeatable Power Query transformations, dynamic array formulas, revenue growth decomposition, market concentration analysis, package-size dependency analysis, and a statistical test of the price-volume relationship.

### Business Scenario

Management wants to understand how manufacturers, brands, product attributes, package types and package sizes contribute to commercial performance. The raw data mixes manufacturer-level totals, brand-level totals and individual product records, which makes direct analysis unreliable without preprocessing.

| Tool                    | Techniques and Features                                                              |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Microsoft Excel         | Structured Tables, Data Validation, Conditional Formatting                           |
| Power Query             | Conditional Columns, Fill Down, Data Type Conversion, Text Transformation, Filtering |
| Excel Pivot Tables      | Grouped Aggregation, Slicers, Filter Context                                         |
| Excel Functions         | SUMIF, SUMIFS, COUNTIFS, GETPIVOTDATA, IF, IFERROR                                   |
| Dynamic Array Functions | UNIQUE, SORT, FILTER, SORTBY, HSTACK, CHOOSECOLS, LET, TAKE                          |
| Statistical Analysis    | CORREL, R-squared, Linear Trendlines, Outlier Sensitivity                            |
| Data Visualization      | KPI Cards, Bar Charts, Scatter Plots, Executive Dashboard                            |

The solution needed to:

- Monitor revenue, sales volume and average selling price.
- Identify high-performing manufacturers and emerging competitors.
- Evaluate product segment growth and market opportunities.
- Investigate market share and competitive concentration.
- Assess brand dependency on individual package sizes.
- Examine the relationship between average selling price and sales volume.
- Communicate findings and recommendations through an executive dashboard.

---

## Data

The dataset was supplied as part of a Baby Care Product Analysis coursework project. The manufacturer names appear to be anonymized or fictional, so the results should not be read as statements about real companies.

| Characteristic                | Description                                                    |
| ----------------------------- | -------------------------------------------------------------- |
| Source records                | 818 (551 product items, 160 brand rows, 107 manufacturer rows) |
| Cleaned product records       | 502                                                            |
| Manufacturers in cleaned data | 98                                                             |
| Distinct brand names          | 138                                                            |
| Reporting periods             | 2022, 2023 and YTD 2024                                        |
| Revenue unit                  | Thousands of US dollars                                        |
| Volume unit                   | Thousands of units                                             |
| Final analytical columns      | 12                                                             |
| Package types                 | BAGS (500 records), BOX (2 records)                            |

**Product category and units.** The source does not state the product category or define a "unit". The product descriptions (for example `W 120 BAG`) suggest packs of baby wipes, so average price (about $0.026 per unit) is revenue divided by volume and should be read as a price per counted unit.

**Period comparison.** The year-on-year analysis compares full-year 2022 and 2023. YTD 2024 is kept in the interactive report but is excluded from full-year growth comparisons.

---

## Tools and Technologies

| Tool                    | Techniques and Features                                                              |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Microsoft Excel         | Structured Tables, Data Validation, Conditional Formatting, Named Ranges             |
| Power Query             | Conditional Columns, Fill Down, Data Type Conversion, Text Transformation, Filtering |
| Pivot Tables            | Grouped Aggregation, Slicers, Filter Context                                         |
| Excel Functions         | SUMIF, SUMIFS, COUNTIF, COUNTIFS, GETPIVOTDATA, IF, IFERROR, LARGE, CORREL, TEXT     |
| Dynamic Array Functions | UNIQUE, SORT, SORTBY, FILTER, LET, HSTACK, CHOOSECOLS, TAKE                          |
| Statistical Analysis    | Pearson correlation, R-squared, outlier sensitivity testing, quadrant analysis       |
| Data Visualization      | KPI cards, bar charts, scatter plot, executive dashboard                             |

---

## Project Architecture

```text
Original Hierarchical Data (PQ_Source)
          |
          v
Power Query Transformation
          |
          v
Cleaned Analytical Dataset (Cleaned_Data)
          |
          +-----------------------+
          |                       |
          v                       v
      Pivot Tables          Business Analysis
          |                       |
          v                       |
  Interactive Report              |
          |                       |
          +-----------+-----------+
                      |
                      v
              Executive Summary
```

| Worksheet          | Purpose                                                         |
| ------------------ | --------------------------------------------------------------- |
| Executive_Summary  | Executive dashboard, KPIs, charts and strategic recommendations |
| Performance_Report | Interactive manufacturer performance report                     |
| Business_Analysis  | Six detailed analytical investigations                          |
| Pivot_Data         | Supporting data aggregation                                     |
| Cleaned_Data       | Transformed product-level analytical dataset                    |
| PQ_Source          | Original hierarchical source data                               |

The source, transformation, aggregation, analysis and presentation layers are kept on separate sheets to make the workbook easier to maintain and audit.

---

## Data Preparation and Validation

### Transformation steps

Power Query was used to create a repeatable preparation process:

1. Standardized multi-row headers into a single header row.
2. Identified manufacturer, brand and product (item) records using the `Record Type` column.
3. Created Manufacturer and Brand columns with conditional logic.
4. Propagated hierarchy values down to each product using Fill Down.
5. Removed manufacturer-level and brand-level aggregate records.
6. Removed 49 product records in which all six sales metrics were missing.
7. Trimmed and standardized text values.
8. Assigned data types.
9. Checked for duplicate records and missing descriptive fields.
10. Produced a 12-column dataset of 502 product records.

Products with partially missing sales data were kept, so valid observations in other periods were not lost.

### Record reconciliation

| Step                                      |  Records |
| ----------------------------------------- | -------: |
| Source records                            |      818 |
| of which product items                    |      551 |
| Items removed (all sales metrics missing) |      -49 |
| **Cleaned product records**               |  **502** |
| Manufacturers in source / in cleaned data | 107 / 98 |

The nine manufacturers that disappear had no usable product records.

### Validation checks

- **Totals reconcile.** The cleaned dataset sums to the source's manufacturer-level totals (for example 2022 revenue of 11,880 and 2022 volume of 470,248, both in thousands), which confirms that no aggregate rows were double-counted.
- **Brand-level rows were not used for totals.** The source contains a brand-tagged row with no manufacturer (`FreshClean`) whose values exceed the entire market's total. It is a brand-level aggregate outside the manufacturer hierarchy, so it is excluded from the product-level dataset.
- **Non-additive metrics were recalculated.** Prices, growth rates and shares are rebuilt from summed numerators and denominators rather than averaged.
- **Known data exception.** One product has a recorded 2022 volume but no 2022 revenue.

### Treatment of missing values

Blank sales values are treated as no recorded sales when totals are calculated. The source does not say whether a blank means "not sold" or "not reported". This matters most for manufacturers that appear for the first time in 2023, whose growth rates are therefore very large or undefined (see Section B).

---

## Interactive Performance Report

![Interactive Performance Report](images/performance_report.png)

The manufacturer performance report shows revenue, volume and weighted average selling price for 2022, 2023 and YTD 2024, together with year-on-year growth for each. Four slicers filter the report by:

- Package Type (note: 500 of 502 records are BAGS, so this slicer has limited effect)
- Package Size
- Product Attributes
- Brand

`GETPIVOTDATA` retrieves values by manufacturer name rather than cell position, so the report stays correct as Pivot Table filters change. `IFERROR` logic hides reference errors for manufacturers that a filter excludes.

---

## Business Analysis

### A. Overall Market Performance

| Metric                |     2022 |     2023 | YoY Growth |
| --------------------- | -------: | -------: | ---------: |
| Revenue               |  $11.88M |  $12.26M |     +3.24% |
| Sales volume          |  470.25M |  475.05M |     +1.02% |
| Average selling price | $0.02526 | $0.02582 |     +2.20% |

Revenue growth was decomposed into volume, price and interaction effects:

| Growth Driver            | Revenue Impact | Contribution |
| ------------------------ | -------------: | -----------: |
| Volume effect            |       $121,237 |       31.52% |
| Average price effect     |       $260,790 |       67.79% |
| Interaction effect       |         $2,661 |        0.69% |
| **Total revenue growth** |   **$384,689** |  **100.00%** |

The price effect explains most of the growth, but average price is a blend of price and product mix, so it should not be read as like-for-like price increases.

### B. Manufacturer Growth Analysis

Rankings use a configurable minimum 2022 sales volume of one million units, which leaves **33 eligible manufacturers**. The threshold keeps tiny bases from dominating the rankings, but it also excludes manufacturers with no 2022 sales.

**Top manufacturers by relative revenue growth (eligible manufacturers):**

| Manufacturer        | Revenue Growth | 2022 Revenue Base |
| ------------------- | -------------: | ----------------: |
| ErusHealth Products |       +761.86% |           $28,101 |
| MoreBeauty          |       +212.30% |           $27,205 |
| Voyage Turkey       |        +87.14% |          $131,491 |

**Top manufacturers by absolute revenue growth (eligible manufacturers):**

| Manufacturer        | Additional Revenue |
| ------------------- | -----------------: |
| Proctor & Wager     |           $283,164 |
| ErusHealth Products |           $214,093 |
| Voyage Turkey       |           $114,581 |

**New entrants.** 18 manufacturers have no 2022 sales, and they sit outside the eligible set. The largest is Esburg Health, which recorded $170,665 of revenue in 2023 from a zero base. Across all manufacturers it would rank third for absolute revenue growth, ahead of Voyage Turkey.

The fastest-growing manufacturers are not the largest contributors to incremental market revenue, and the very high percentages come from small starting bases.

### C. Product Attribute Performance

| Product Attribute             | Revenue Growth | Revenue Change |
| ----------------------------- | -------------: | -------------: |
| Alcohol Free                  |        +21.16% |      +$481,745 |
| Sensitive                     |        +13.77% |      +$188,784 |
| PH Balanced                   |         -1.67% |      -$102,231 |
| Without Extra Protection/Care |         -6.03% |      -$118,787 |
| Hypoallergenic                |        -38.24% |       -$35,869 |
| Alcohol Free & Hypoallergenic |        -44.99% |       -$28,955 |

Alcohol Free and Sensitive were the only segments to grow. Alcohol Free's gain alone exceeds the market's total net growth, which means other segments were shrinking in aggregate.

PH Balanced remains the largest segment (48.94% of 2023 revenue), even though its volume fell 6.53%.

### D. Market Leadership and Market Share

| Manufacturer           | 2022 Volume Share | 2023 Volume Share | 2023 Revenue Share |
| ---------------------- | ----------------: | ----------------: | -----------------: |
| VigaLife               |            26.79% |            26.86% |             27.95% |
| Proctor & Wager        |             9.78% |            11.33% |             17.14% |
| Fulya Beauty           |            12.21% |             9.38% |              6.71% |
| SepaTextiles           |             7.68% |             6.09% |              4.32% |
| Intelligent Initiative |             4.93% |             4.56% |              4.14% |

- **Concentration.** The top five manufacturers by 2023 volume hold 60.25% of 2023 revenue. Revenue CR3 is 51.80%.
- **Volume CR5 decline.** Taking each year's own top five, combined volume share fell from 62.40% (2022) to 58.22% (2023). Tracking the same five manufacturers instead, it fell from 61.39% to 58.22%. Either way, manufacturers outside the top five gained volume share.
- **Pricing position.** Proctor & Wager's revenue share (17.14%) is well above its volume share (11.33%), while Fulya Beauty shows the reverse. This suggests different price positioning across the leaders.

### E. Brand and Package Size Performance

A dynamic brand selector investigates package-size performance. FRESHMAKER (a single-manufacturer brand) is the featured case.

| Metric                                 |  Result |
| -------------------------------------- | ------: |
| Revenue growth                         | -21.37% |
| Volume growth                          | -26.62% |
| Leading package size                   |     120 |
| Leading package revenue share (2023)   |  89.94% |
| Total revenue decline                  | $95,631 |
| Share of decline from package size 120 |  80.92% |

FRESHMAKER illustrates the difference between having several products and having a diversified revenue base: nearly all its revenue and nearly all its decline sit in one package size.

Six brand names are shared by more than one manufacturer, so selecting one of those names combines records from both.

### F. Price-Volume Relationship

![Price-Volume Relationship](images/price_volume_analysis.png)

Across the 33 eligible manufacturers:

| Statistical Metric                               |  Result |
| ------------------------------------------------ | ------: |
| Pearson correlation                              | -0.3715 |
| R-squared                                        |  13.80% |
| Correlation excluding ErusHealth Products        | -0.1830 |
| R-squared excluding ErusHealth Products          |   3.35% |
| Manufacturers with inverse price-volume movement |  66.67% |

The moderate negative correlation weakens sharply when one manufacturer is removed. ErusHealth Products cut its average price by about 19% while volume rose about 960%, which is enough to drive the overall result.

Snowball Cologne also cut its average price (-18.78%), yet its volume fell 29.16%, so lower prices did not lift sales there. A general price-cut strategy cannot be justified from this correlation alone.

---

## Key Challenges and Solutions

| Challenge                                                                                    | Solution                                                                                                               |
| -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Hierarchical source data.** Manufacturer and brand details sat in separate aggregate rows. | Conditional columns and Fill Down in Power Query attached them to each product before the aggregate rows were removed. |
| **Double-counting risk.** Manufacturer totals, brand totals and product rows coexisted.      | Kept only product-level records and reconciled the result to the manufacturer totals.                                  |
| **Missing and inconsistent sales data.**                                                     | Removed records with all six metrics missing, kept partially populated records, and documented the exceptions.         |
| **Dynamic report references.** Cell references broke when Pivot Table filters changed.       | Used GETPIVOTDATA with manufacturer-driven references and error handling.                                              |
| **Non-additive metrics.** Average prices, growth rates and shares cannot be summed.          | Rebuilt each ratio from aggregated numerators and denominators.                                                        |
| **Static ranking tables.** Fixed ranges need manual upkeep when criteria change.             | Combined LET, HSTACK, FILTER, SORTBY, CHOOSECOLS and TAKE for configurable rankings.                                   |
| **Spill range obstructions.** Brands have different numbers of package sizes.                | Reserved extra worksheet space for dynamic arrays to expand.                                                           |
| **Outlier influence.** One manufacturer's growth distorted the price-volume result.          | Ran the correlation with and without the outlier and added quadrant analysis.                                          |

---

## Recommendations

These are areas for further investigation, not demonstrated outcomes of implemented actions.

1. **Product growth.** Investigate demand, distribution and expansion opportunities in Alcohol Free and Sensitive, the only growing segments, while protecting the large PH Balanced category.
2. **Competitive positioning.** Monitor established leaders such as VigaLife and Proctor & Wager alongside fast-growing and new entrants such as ErusHealth Products and Esburg Health, and identify what is driving their gains.
3. **Portfolio concentration.** Investigate the decline in FRESHMAKER's package size 120 and explore ways to diversify its revenue.
4. **Pricing.** Avoid uniform price reductions until product-level pricing, demand, promotion and profitability data have been analyzed.

---

## Limitations

- Only two comparable full-year periods are available.
- YTD 2024 cannot be compared directly with full-year 2023.
- Changes in average price reflect product mix as well as price changes.
- Cost, profitability, distribution and promotional data are not available.
- Correlation does not establish causation or price elasticity.
- Market shares describe the supplied dataset, not necessarily the whole industry.
- Blank sales values are treated as no recorded sales, and the source does not say whether blanks mean "not sold" or "not reported".
- Manufacturers with no 2022 sales fall outside the volume-threshold rankings.
- The very high growth rates for small manufacturers reflect small starting bases.
- Some brand names are shared across manufacturers, so selecting them combines records.
- One product has 2022 volume but no 2022 revenue.
- The product category and unit definition are inferred from product descriptions.

---

## What I Learned

**Technical**

- Building repeatable transformation workflows in Power Query.
- Flattening hierarchical data into an analysis-ready table.
- Designing filter-responsive reports with Pivot Tables and GETPIVOTDATA.
- Building dynamic analytical tables with modern Excel array functions.
- Aggregating non-additive metrics correctly.
- Testing the robustness of a statistical result against outliers.

**Analytical**

- Turning stakeholder needs into measurable business questions.
- Distinguishing relative growth from absolute financial impact.
- Reading market share and concentration in context.
- Reconciling results to source totals, and catching errors that never produce a visible Excel error.
- Communicating findings with their limits stated.

---

## How to Use the Workbook

1. Open `Baby_Care_Market_Analysis.xlsx` in a recent version of Microsoft 365 (dynamic array functions are required).
2. Start with **Executive_Summary** for an overview.
3. Use **Performance_Report** and its slicers to explore manufacturers.
4. Use **Business_Analysis** for detailed findings, rankings and the brand selector. The minimum-volume threshold is configurable.
5. Review **Cleaned_Data** and **PQ_Source** to follow the data preparation.
6. Use **Data > Refresh All** to refresh the Power Query output and Pivot Tables.

---

## Repository Structure

```text
Baby-Care-Market-Intelligence-Manufacturer-Performance-Analysis/
├── README.md
├── Baby_Care_Market_Analysis.xlsx
├── images/
│   ├── executive_summary.png
│   ├── performance_report.png
│   └── price_volume_analysis.png
├── documentation/
│   ├── data_dictionary.md
│   └── methodology.md
├── powerquery/
│   └── clean_data.pq
└── data/
    └── cleaned_data.csv
```

- [Excel workbook](Baby_Care_Market_Analysis.xlsx)
- [Data dictionary](documentation/data_dictionary.md)
- [Methodology](documentation/methodology.md)

---

## Acknowledgements

The project originated from a Baby Care Product Analysis coursework assignment. I extended it with Power Query, dynamic reporting, commercial performance analysis, statistical evaluation and an executive dashboard.
