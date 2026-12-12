# Baby Care Market Intelligence & Manufacturer Performance Analysis

**An end-to-end market intelligence and business performance analysis solution using Microsoft Excel and Power Query.**

## Skills

`Microsoft Excel` `Power Query` `ETL` `Data Cleaning` `Data Transformation` `Pivot Tables` `Dynamic Arrays` `Business Intelligence` `Statistical Analysis` `Data Visualization` `Dashboarding` `Market Analysis`

## Project Type

Personal Learning / Portfolio Project — Extended Coursework

## Executive Summary Dashboard

![Executive Summary Dashboard](images/executive_summary.png)

## Project Overview

This project analyzes the performance of manufacturers, brands and product segments within the baby care FMCG market.

The objective was to transform hierarchical sales data into a structured analytical dataset, develop an interactive manufacturer performance report, investigate commercial performance and communicate actionable business insights through an executive dashboard.

The project extends beyond conventional Excel Pivot Table analysis by incorporating repeatable Power Query transformations, dynamic array formulas, revenue growth decomposition, competitive positioning, product concentration analysis and statistical evaluation of price-volume relationships.

## Tools and Technologies

| Tool                    | Techniques and Features                                                              |
| ----------------------- | ------------------------------------------------------------------------------------ |
| Microsoft Excel         | Structured Tables, Data Validation, Conditional Formatting                           |
| Power Query             | Conditional Columns, Fill Down, Data Type Conversion, Text Transformation, Filtering |
| Excel Pivot Tables      | Grouped Aggregation, Slicers, Filter Context                                         |
| Excel Functions         | SUMIF, SUMIFS, COUNTIFS, GETPIVOTDATA, IF, IFERROR                                   |
| Dynamic Array Functions | UNIQUE, SORT, FILTER, SORTBY, HSTACK, CHOOSECOLS, LET, TAKE                          |
| Statistical Analysis    | CORREL, R-squared, Linear Trendlines, Outlier Sensitivity                            |
| Data Visualization      | KPI Cards, Bar Charts, Scatter Plots, Executive Dashboard                            |

## Data Source

The dataset was supplied as part of a Baby Care Product Analysis coursework project involving FMCG sales performance.

| Dataset Characteristic         | Description              |
| ------------------------------ | ------------------------ |
| Original records               | 818 hierarchical records |
| Original product-level records | 551                      |
| Cleaned product records        | 502                      |
| Manufacturers                  | 98                       |
| Distinct brand names           | 138                      |
| Product attribute categories   | 6                        |
| Reporting periods              | 2022, 2023 and YTD 2024  |
| Revenue measurement            | Thousands of US dollars  |
| Volume measurement             | Thousands of units       |
| Final analytical columns       | 12                       |

The primary year-on-year analysis focuses on 2022 and 2023. YTD 2024 data is retained in the interactive report but excluded from direct full-year growth comparisons.

## Business Scenario

Management requires a comprehensive view of performance within the baby care market to understand how manufacturers, brands, product attributes, package types and package sizes contribute to overall commercial performance.

The original data contains a mixture of manufacturer-level aggregates, brand-level aggregates and individual product records, making direct analysis unreliable without preprocessing.

The business requires an analytical solution that can:

- Monitor revenue, sales volume and average selling prices.
- Identify high-performing manufacturers and emerging competitors.
- Evaluate product segment growth and market opportunities.
- Investigate market share and competitive concentration.
- Assess brand dependency on individual package sizes.
- Examine the relationship between average selling prices and sales volumes.
- Communicate findings and recommendations through an executive dashboard.

## Project Summary

Developed a multi-layer Excel business intelligence solution that transforms hierarchical source data into an analysis-ready dataset using Power Query.

Built an interactive manufacturer performance report supported by Pivot Tables, GETPIVOTDATA and four slicers. Extended the analysis through six structured business investigations and consolidated the most commercially significant findings into an executive summary dashboard.

The solution emphasizes reproducibility, dynamic calculations, data validation and evidence-based business recommendations.

## Project Architecture

```text
Original Hierarchical Data
          |
          v
Power Query Transformation
          |
          v
Cleaned Analytical Dataset
          |
          +-----------------------+
          |                       |
          v                       v
      Pivot Tables          Business Analysis
          |                       |
          v                       |
  Interactive Report             |
          |                       |
          +-----------+-----------+
                      |
                      v
              Executive Summary
```

## Workbook Structure

| Worksheet          | Purpose                                                         |
| ------------------ | --------------------------------------------------------------- |
| Executive_Summary  | Executive dashboard, KPIs, charts and strategic recommendations |
| Performance_Report | Interactive manufacturer performance report                     |
| Business_Analysis  | Six detailed analytical investigations                          |
| Pivot_Data         | Supporting data aggregation                                     |
| Cleaned_Data       | Transformed product-level analytical dataset                    |
| PQ_Source          | Original hierarchical source data                               |

The workbook separates the source, transformation, aggregation, analytical and presentation layers to improve maintainability and transparency.

## Data Preparation and Transformation

Power Query was used to create a repeatable data preparation process.

The main transformations included:

1. Standardizing multi-row headers into a single header structure.
2. Identifying manufacturer, brand and individual product records.
3. Creating manufacturer and brand columns using conditional logic.
4. Propagating hierarchical information using Fill Down.
5. Removing manufacturer-level and brand-level aggregate records.
6. Removing 49 product records with completely missing sales metrics.
7. Standardizing text values and removing unnecessary whitespace.
8. Assigning appropriate data types.
9. Checking for duplicate records and missing descriptive fields.
10. Producing a structured analytical dataset containing 502 product records.

Partially missing sales observations were retained to avoid removing products with valid performance data in other reporting periods.

## Interactive Performance Report

![Interactive Performance Report](images/performance_report.png)

The manufacturer performance report provides revenue, volume and weighted average selling prices for 2022, 2023 and YTD 2024.

The report also calculates year-on-year growth for revenue, volume and average selling price.

Four slicers allow users to explore performance by:

- Package Type
- Package Size
- Product Attributes
- Brand

GETPIVOTDATA retrieves aggregated values according to manufacturer identity rather than worksheet position, allowing the report to respond to changing Pivot Table filter contexts.

Error-handling logic prevents excluded manufacturers from displaying unnecessary reference errors.

## Business Analysis

### A. Overall Market Performance

Evaluated market-wide revenue, volume and average selling price growth between 2022 and 2023.

| Metric                |     2022 |     2023 | YoY Growth |
| --------------------- | -------: | -------: | ---------: |
| Revenue               |  $11.88M |  $12.26M |     +3.24% |
| Sales Volume          |  470.25M |  475.05M |     +1.02% |
| Average Selling Price | $0.02526 | $0.02582 |     +2.20% |

Revenue growth decomposition identified the following contributions to incremental revenue:

| Growth Driver        | Revenue Impact | Contribution |
| -------------------- | -------------: | -----------: |
| Volume effect        |       $121,237 |       31.52% |
| Average price effect |       $260,790 |       67.79% |
| Interaction effect   |         $2,661 |        0.69% |
| Total revenue growth |       $384,689 |      100.00% |

The average price effect accounted for the majority of incremental market revenue, although this may include changes in product mix.

### B. Manufacturer Growth Analysis

Developed dynamic manufacturer rankings using a configurable minimum 2022 sales volume threshold of one million units.

The threshold identified 33 eligible manufacturers.

**Top manufacturers by relative revenue growth:**

| Manufacturer        | Revenue Growth |
| ------------------- | -------------: |
| ErusHealth Products |       +761.86% |
| MoreBeauty          |       +212.30% |
| Voyage Turkey       |        +87.14% |

**Top manufacturers by absolute revenue growth:**

| Manufacturer        | Additional Revenue |
| ------------------- | -----------------: |
| Proctor & Wager     |           $283,164 |
| ErusHealth Products |           $214,093 |
| Voyage Turkey       |           $114,581 |

The analysis demonstrates that the fastest-growing manufacturer is not necessarily the largest contributor to incremental market revenue.

### C. Product Attribute Performance

Segmented the market by product attributes to evaluate revenue growth, volume growth, average prices, market share and contribution to overall growth.

| Product Attribute             | Revenue Growth |
| ----------------------------- | -------------: |
| Alcohol Free                  |        +21.16% |
| Sensitive                     |        +13.77% |
| PH Balanced                   |         -1.67% |
| Without Extra Protection/Care |         -6.03% |
| Hypoallergenic                |        -38.24% |
| Alcohol Free & Hypoallergenic |        -44.99% |

Alcohol Free products generated approximately $481,745 in additional revenue, exceeding the market's total net revenue growth.

PH Balanced remained the largest product segment, accounting for approximately 48.94% of 2023 revenue despite declining sales volumes.

### D. Market Leadership and Market Share

Analyzed manufacturer revenue and volume market shares, percentage-point changes and market concentration.

**Top five manufacturers by 2023 volume market share:**

| Manufacturer           | Volume Market Share |
| ---------------------- | ------------------: |
| VigaLife               |              26.86% |
| Proctor & Wager        |              11.33% |
| Fulya Beauty           |               9.38% |
| SepaTextiles           |               6.09% |
| Intelligent Initiative |               4.56% |

The analysis also incorporated CR3 and CR5 concentration ratios.

The five largest manufacturers accounted for 60.25% of market revenue in 2023, while their combined volume share declined from 62.40% in 2022 to 58.22% in 2023.

This indicates that manufacturers outside the top five collectively gained a greater proportion of sales volume.

### E. Brand and Package Size Performance

Developed a dynamic brand selector to investigate package-size performance using multidimensional aggregation.

FRESHMAKER was selected as the primary business case.

| Metric                        |  Result |
| ----------------------------- | ------: |
| Revenue growth                | -21.37% |
| Volume growth                 | -26.62% |
| Leading package size          |     120 |
| Leading package revenue share |  89.94% |
| Total revenue decline         | $95,631 |

Package size 120 accounted for approximately 80.92% of the brand's net annual revenue decline.

The findings highlight the difference between having multiple products and having a diversified revenue portfolio.

### F. Price-Volume Relationship

Investigated whether changes in average selling prices were associated with changes in sales volume across 33 eligible manufacturers.

![Price-Volume Relationship](images/price_volume_analysis.png)

| Statistical Metric                                |  Result |
| ------------------------------------------------- | ------: |
| Pearson correlation                               | -0.3715 |
| R-squared                                         |  13.80% |
| Correlation excluding ErusHealth Products         | -0.1830 |
| R-squared excluding ErusHealth Products           |   3.35% |
| Manufacturers with inverse price-volume movements |  66.67% |

The negative linear relationship weakened considerably when an influential manufacturer was excluded.

Snowball Cologne recorded the largest average price reduction of approximately 18.78%, yet its sales volume declined by 29.16%.

The analysis demonstrates why a general price reduction strategy cannot be justified solely by an observed negative correlation.

## Key Challenges and Solutions

### 1. Hierarchical Source Data

**Challenge:** Manufacturer and brand information was stored in separate aggregate rows rather than attached to individual products.

**Solution:** Created conditional columns in Power Query and used Fill Down to propagate manufacturer and brand information before removing aggregate records.

### 2. Potential Double-Counting

**Challenge:** The source contained manufacturer totals, brand totals and individual product sales within the same dataset.

**Solution:** Retained only product-level records after mapping the necessary descriptive information, preventing duplicate aggregation.

### 3. Missing and Inconsistent Sales Data

**Challenge:** Some products contained completely missing sales metrics, while others had valid observations in only certain reporting periods.

**Solution:** Removed records with all six sales metrics missing while preserving partially populated records. Documented the remaining financial-data exception.

### 4. Dynamic Report References

**Challenge:** Traditional cell references could retrieve incorrect manufacturer values when Pivot Table filters changed.

**Solution:** Implemented GETPIVOTDATA with dynamic manufacturer references and appropriate error handling.

### 5. Non-Additive Business Metrics

**Challenge:** Average selling prices, growth rates and market shares cannot be meaningfully aggregated by simple summation.

**Solution:** Recalculated ratios using the appropriate aggregated numerators and denominators and reconciled results against source-data totals.

### 6. Dynamic Analytical Tables

**Challenge:** Static manufacturer rankings and fixed analytical ranges require manual maintenance when business criteria change.

**Solution:** Combined LET, HSTACK, FILTER, SORTBY, CHOOSECOLS and TAKE to develop dynamic rankings and configurable analytical tables.

### 7. Dynamic Spill Range Management

**Challenge:** Brands contain different numbers of package sizes, creating potential spill-range obstructions.

**Solution:** Reserved additional worksheet space for dynamic arrays to expand.

### 8. Statistical Interpretation and Outliers

**Challenge:** Exceptional manufacturer growth could disproportionately influence the observed price-volume relationship.

**Solution:** Applied correlation analysis, scatter plots, quadrant analysis and outlier sensitivity testing to evaluate the robustness of the findings.

## Business Impact and Recommendations

The analysis identifies several areas for further management investigation.

### Product Growth Opportunities

Alcohol Free and Sensitive products were the only product attribute segments to record positive revenue growth.

**Recommendation:** Investigate demand, distribution and expansion opportunities within these segments while protecting the established PH Balanced product category.

### Competitive Positioning

VigaLife maintained market leadership, while emerging manufacturers such as ErusHealth Products achieved exceptional growth.

**Recommendation:** Monitor established competitors alongside rapidly growing manufacturers and investigate the commercial factors supporting their performance.

### Product Portfolio Concentration

FRESHMAKER generated approximately 90% of its revenue from package size 120.

**Recommendation:** Investigate the declining sales of its leading package size and evaluate opportunities to diversify revenue across the product portfolio.

### Pricing Strategy

The observed price-volume relationship was sensitive to influential observations.

**Recommendation:** Avoid uniform price reductions without further product-level pricing, demand, promotional and profitability analysis.

These recommendations represent evidence-based opportunities for investigation rather than demonstrated outcomes from implemented business interventions.

## Analytical Limitations

- The dataset contains only two comparable full-year reporting periods.
- YTD 2024 cannot be directly compared with full-year 2023.
- Changes in average selling price may reflect changes in product mix rather than individual product price changes.
- Cost, profitability, distribution and promotional data are unavailable.
- Correlation does not establish causation or causal price elasticity.
- Market shares represent the market covered by the supplied dataset, not necessarily the entire FMCG industry.
- Some brand names are shared across manufacturers; selecting these names aggregates their associated records.
- One product contains recorded 2022 sales volume without a corresponding recorded revenue value.

## What I Learned

### Technical Skills

- Building repeatable data transformation workflows using Power Query.
- Converting hierarchical source data into a flat analytical structure.
- Designing filter-responsive reports using Pivot Tables and GETPIVOTDATA.
- Developing dynamic analytical tables using modern Excel array functions.
- Correctly aggregating non-additive business metrics.
- Performing statistical analysis using correlation and sensitivity testing.
- Designing executive dashboards that communicate commercially relevant insights.

### Analytical and Business Skills

- Translating stakeholder requirements into measurable business questions.
- Distinguishing relative growth from absolute financial impact.
- Evaluating market share, competitive positioning and product concentration.
- Recognizing the limitations of descriptive statistical analysis.
- Reconciling analytical results against source data.
- Identifying calculation errors that do not generate visible Excel errors.
- Communicating findings and recommendations while acknowledging uncertainty.

## Why It Matters

This project demonstrates my ability to manage the complete data analytics lifecycle, from raw data preparation and transformation to business analysis, interactive reporting and executive-level communication.

It reflects practical competencies relevant to data analyst, business intelligence and commercial analytics roles.

The emphasis is not only on producing a dashboard but also on developing reliable analytical logic, validating results, investigating business performance and communicating evidence-based recommendations.

## How to Use the Workbook

1. Open the Excel workbook using a recent version of Microsoft 365.
2. Begin with the Executive_Summary worksheet for an overview of market performance.
3. Navigate to Performance_Report to explore manufacturers using the available slicers.
4. Use Business_Analysis to investigate detailed findings, manufacturer rankings and brand performance.
5. Review Cleaned_Data and PQ_Source to understand the data preparation process.
6. Use Data → Refresh All when refreshing the underlying data and reports, subject to source availability.

Microsoft 365 is recommended because the workbook uses modern dynamic array functions.

## Repository Structure

```text
Baby-Care-Market-Analysis/
├── README.md
├── Baby_Care_Market_Analysis.xlsx
├── images/
│   ├── executive_summary.png
│   ├── performance_report.png
│   └── price_volume_analysis.png
└── documentation/
    ├── data_dictionary.md
    └── methodology.md
```

## Project Links

- [Excel Analytical Workbook](Baby_Care_Market_Analysis.xlsx)
- [Executive Summary Dashboard](images/executive_summary.png)
- [Interactive Performance Report](images/performance_report.png)
- [Price-Volume Analysis](images/price_volume_analysis.png)

## Acknowledgements

The project originated from a Baby Care Product Analysis coursework assignment. The analytical methodology was extended to incorporate Power Query, dynamic reporting, commercial performance analysis, statistical evaluation and executive dashboard design.
