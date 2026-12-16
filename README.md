# Power BI DAX Practice

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square) ![DAX](https://img.shields.io/badge/DAX-475569?style=flat-square) ![Data Modeling](https://img.shields.io/badge/Data_Modeling-0078D4?style=flat-square)

## Overview

I used Power BI to practice sales analysis and DAX calculations across a dimensional sales model. Twenty DAX exercises covering sales KPIs, time intelligence, ranking, dynamic measures and relationship activation.

## Analytical design

```mermaid
flowchart LR
    A[Sales facts] --> C[Power BI semantic model]
    B[Product and date dimensions] --> C
    C --> D[DAX calculations]
    D --> E[Report visuals]
```

The diagram shows the analytical flow rather than exact model relationships.

## Report pages

| Page | Visual types | Fields and measures |
| --- | --- | --- |
| 1. total sales | card | `Table.TotalSales` |
| 2. month name | tableEx | `DimDate.FullDateAlternateKey.Variation.Date Hierarchy.Year`, `DimDate.MonthName` |
| 3. distinct customers | card | `Table.DistinctCustomers` |
| 4. total sales current year | card | `myMeasures.TotalSalesCurrentYear` |
| 5. total sales SPLY | card | `myMeasures.TotalSalesSPLY` |
| 6. running total order date | tableEx | `DimDate.FullDateAlternateKey`, `myMeasures.RunningTotalSales` |
| 7. CY vs LY sales | card | `myMeasures.CYsales`, `myMeasures.LYsales`, `myMeasures.DiffCYandLYsales` |
| 8. growth report | card | `myMeasures.CYsales`, `myMeasures.LYsales`, `myMeasures.%growthSales` |
| 9. KPI measure | tableEx | `DimProductCategory.EnglishProductCategoryName`, `myMeasures.KPImeasure`, `myMeasures.TotalSales` |
| 10. US sales | card | `myMeasures.TotalSales`, `myMeasures.USsales` |
| 11. product ranking by sales | tableEx | `DimProduct.EnglishProductName`, `myMeasures.productRankFromSales` |
| 12. avg sales per day | tableEx | `FactInternetSales.OrderDate.Variation.Date Hierarchy.Year`, `FactInternetSales.OrderDate.Variation.Date Hierarchy.Month`, `FactInternetSales.OrderDate.Variation.Date Hierarchy.Day`, `myMeasures.AvgSalesPerDay` |
| 13. MTD, QTD, YTD | lineChart | `DimDate.FullDateAlternateKey`, `myMeasures.MTD`, `myMeasures.QTD`, `myMeasures.YTD` |
| 14. variance | card | `myMeasures.Variance` |
| 15. activate relationship | card | `myMeasures.activateRelationship` |
| 16. count purchases exceeded 2000 | card | `myMeasures.BigCustomers` |
| 17. dynamic measure | slicer, card | `MetricSelector.Metric`, `MetricSelector.DynamicMetric` |
| 18. top 5 sales | tableEx | `DimProduct.EnglishProductName`, `myMeasures.Top5sales` |
| 19. sumx | tableEx | `FactInternetSales.ProductKey`, `myMeasures.TotalRevenue` |
| 20. bike sales | tableEx | `FactInternetSales.ProductKey`, `myMeasures.BikeSales` |

## DAX exercises

I kept my [written solutions](dax/practice-assignment.txt) alongside the report so each calculation can be reviewed independently. The exercises cover totals, distinct customers, running totals, year-over-year growth, KPI categories, country filters, ranking, daily averages, period-to-date measures, target variance, relationship activation, high-value customers, dynamic metric selection, top-five products and iterator functions.

The revenue exercise follows the requested quantity × sales amount formula; if SalesAmount is already an extended line amount, that formula would double-count quantity in a real sales model.

## Run locally

1. Open [`practice-assignment.pbix`](report/practice-assignment.pbix) in Power BI Desktop.
2. Review the model relationships and measures in Model view.
3. Explore the report pages and slicers.
4. If refreshing requires a source connection, configure your own authorized data source.

The PBIX includes an embedded data model. No separate source dataset is included.
