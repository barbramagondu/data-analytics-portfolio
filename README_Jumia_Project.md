# Jumia E-commerce Product Performance Analysis

## Project overview

This project analyses a Jumia product-listing dataset using Microsoft Excel. The aim was to practise a junior data analyst workflow: inspect raw data, clean and prepare fields, calculate useful metrics, explore patterns, and communicate findings through a dashboard.

The analysis focuses on product prices, listed discounts, ratings, and customer review counts.

## Business questions

- How are products distributed across low, medium, and high discount categories?
- Which products have the highest review counts?
- Which products have the largest listed discounts?
- Is there a linear relationship between listed discount and review count?
- Are product prices or review counts meaningfully related to product ratings?

## Tools and techniques

**Tool:** Microsoft Excel

- Data cleaning and validation
- Numeric conversion of price, discount, rating, and review fields
- Calculated columns
- IF / conditional categorisation
- PivotTables and summary tables
- Correlation analysis
- Charts and KPI dashboard
- Written interpretation of findings and data limitations

## Project workflow

1. Preserved the original raw dataset.
2. Worked on a separate cleaned dataset.
3. Standardised price and rating fields and documented cleaning decisions.
4. Added discount amount, rating category, discount category, and price category.
5. Analysed product distributions and ranked products by review count, discount, and rating.
6. Calculated correlations and created visualisations.
7. Summarised the results and limitations in an Excel dashboard and project guide.

## Key results

The cleaned workbook contains **112 product records**.

| Measure | Result |
|---|---:|
| Products analysed | 112 |
| Average current price | KSh 1,185.29 |
| Average old/list price | KSh 1,806.64 |
| Average listed discount | 36.78% |
| Products with numeric ratings | 57 |
| Average available rating | 3.89 / 5 |
| Products with numeric review counts | 57 |

### Correlation findings

| Variables | Correlation | Interpretation |
|---|---:|---|
| Discount and review count | -0.137 | Very weak negative linear association |
| Rating and review count | 0.057 | Almost no linear association |
| Current price and rating | 0.108 | Very weak positive linear association |

These values describe associations in the available records. They do not establish cause and effect.

## Business interpretation

A higher listed discount was not clearly associated with a higher review count in this dataset. Review count and rating also showed almost no linear relationship. A business could use this type of analysis as an initial screen to identify listings that attract attention but have weaker ratings, then investigate the underlying customer feedback.

## Workbook contents

The accompanying Excel workbook includes:

- **Project Guide** — project objective, questions, workflow, key findings, and limitations.
- **Excel_jumia_dataset** — original raw data.
- **Cleaned_Excel_jumia_dataset** — prepared data and calculated fields.
- **Cleaning_log** — data-quality issues and recorded treatments.
- **Trends** — product rankings, correlation results, and business interpretations.
- **Portfolio** — KPI cards and dashboard charts.

## Data quality notes and limitations

- The source workbook contained negative values in the review-count field. The original analysis used `ABS` to convert these values to positive magnitudes. This treatment has been retained for continuity, but the source sign convention has not been independently verified. Review-count conclusions should therefore be treated cautiously until the source values are confirmed.
- Ratings and review counts are available for 57 of the 112 products. Analyses involving these fields use available numeric values; missing values were not imputed.
- Price categories are based on the distribution of current prices in this dataset, using the documented cut-offs in the workbook.
- This is product-listing data, not completed transaction data. It does not show units sold, revenue, profit, or conversion rates. Review count is not the same as sales or demand.
- Correlation does not imply causation.

## Files

- `Barbara_Jumia_Ecommerce_Analytics_Portfolio.xlsx` — cleaned and documented analysis workbook with dashboard.

## What I learned

This project gave me practical experience taking a dataset from raw form through cleaning, analysis, and visual presentation. It strengthened my understanding that data analysis involves more than producing charts: it also requires checking assumptions, documenting decisions, interpreting results carefully, and explaining what the data cannot tell us.
