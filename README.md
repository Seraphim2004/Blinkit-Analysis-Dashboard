# Blinkit Analysis Dashboard

![Dashboard](/Images/Dashboard.png)

An interactive Power BI dashboard built to explore Blinkit grocery sales, understand product-level performance, and compare how outlet characteristics relate to sales and customer ratings. The project uses the supplied **BlinkIT Grocery Data.xlsx** dataset and presents the analysis through KPI cards, charts, and interactive slicers.

## Project Overview

The dashboard brings together sales, product, and outlet information in one report. Instead of looking at individual records in a spreadsheet, users can quickly assess the overall business picture and then drill into specific segments.

The analysis focuses on questions such as:

- How much sales value is represented in the dataset?
- How do sales differ between Low Fat and Regular products?
- Which item categories contribute more to sales?
- How do outlet types, outlet sizes, and outlet locations compare?
- How have sales varied by outlet establishment year?
- How do the selected segments affect average sales, item counts, and ratings?

## Dataset

**Source file:** [Blinkit Grocery Data.xlsx](/Data/BlinkIT%20Grocery%20Data.xlsx)    
**Records:** 8,523  
**Columns:** 12

| Field | Description |
|---|---|
| Item Fat Content | Fat-content category of the product |
| Item Identifier | Unique product identifier |
| Item Type | Product category |
| Outlet Establishment Year | Year the outlet was established |
| Outlet Identifier | Unique outlet identifier |
| Outlet Location Type | Outlet location tier (Tier 1, Tier 2, or Tier 3) |
| Outlet Size | Outlet size category |
| Outlet Type | Type of outlet / supermarket |
| Item Visibility | Visibility measure for the item |
| Item Weight | Product weight |
| Sales | Sales value recorded for the item |
| Rating | Item/customer rating recorded in the dataset |

The report analyses the supplied dataset as provided. It does not represent live Blinkit data or a live connection to Blinkit's systems.

## Dashboard KPIs

The top-level KPI cards provide a quick summary of the data:

- **Total Sales** – the overall sales value across the records in the current filter context.
- **Average Sales** – the average sales value, useful for comparing performance beyond total volume.
- **No. of Items** – the item count represented in the current selection.
- **Average Rating** – the average rating across the selected records.

These KPIs respond to report filters and slicer selections, allowing the user to see how the overall metrics change for a particular product or outlet segment.

## Analysis and Visualisations

### 1. Sales by Item Fat Content

This analysis compares **Low Fat** and **Regular** products using sales value. It helps identify how much each fat-content segment contributes to overall sales and whether the sales mix changes when other filters are applied.

The comparison is useful for understanding product mix, but sales contribution alone should not be interpreted as proof of customer preference or product profitability.

### 2. Sales by Item Type

Products are grouped by their item category and compared using sales. This makes it easier to spot categories that contribute strongly to the overall sales figure and categories with a smaller contribution.

The category-level view can support questions such as which product groups deserve closer attention, how the sales mix is distributed, and whether the leading categories remain the same across outlet types or locations.

### 3. Sales by Outlet Type

Sales are compared across outlet formats, including the supermarket outlet types represented in the dataset and grocery-store outlets. This view helps assess how sales are distributed across different retail formats.

It provides a way to compare outlet performance at an aggregate level. Differences may reflect factors such as outlet format, assortment, scale, or the mix of records in each group; the chart by itself does not establish the cause.

### 4. Sales by Outlet Location Type

The report compares sales across **Tier 1, Tier 2, and Tier 3** outlet locations. This helps reveal how the sales contribution is distributed geographically by the dataset's location-tier classification.

The comparison can be used to explore whether one tier contributes a larger share of sales and whether that pattern changes when filtering by item type, fat content, or outlet size.

### 5. Sales by Outlet Establishment Year

A year-based visual tracks sales against the outlet establishment year. It provides a historical-style comparison of sales across outlets established in different years and can help identify years associated with higher or lower sales in this dataset.

This is a comparison by establishment year, not a time-series of sales transactions. It should therefore not be read as monthly or yearly sales growth.

### 6. Sales by Outlet Size

Outlet size categories are compared to understand how sales are distributed between **Small, Medium, and High** outlets (where present in the source data). This gives another view of outlet-level performance and can be cross-checked against outlet type and location tier.

### 7. Detailed Metrics View

The report also includes a detailed table-style view for reviewing key measures and dimensions together. This complements the summary charts by making it easier to inspect the selected segment rather than relying only on visual comparisons.

## Interactivity and Report Controls

The dashboard includes slicers and a field/metric selection control to make the report exploratory rather than static.

- **Item Type slicer** – filters the report to selected product categories.
- **Outlet Size slicer** – focuses the analysis on a selected outlet-size segment.
- **Outlet Location Type slicer** – filters results by Tier 1, Tier 2, or Tier 3.
- **Metric / field parameter** – allows the user to switch the metric or field used in the relevant visual, rather than maintaining a separate chart for every possible view.
- **Cross-filtering** – selecting a category in a chart can filter or highlight related information elsewhere on the report, depending on the visual interaction settings.

Because the visuals respond to the current filter context, the KPI cards and chart values update as selections are changed. This makes it possible to move from an overall view to a focused comparison without changing the underlying dataset.

## Skills and Tools Used

### Power BI
- **Power BI Desktop** – building the report, arranging visuals, configuring interactions, and creating the dashboard layout.
- **Data visualisation** – selecting appropriate visuals for comparisons, category breakdowns, and KPI summaries.
- **Dashboard design and layout** – organising information into a readable hierarchy, using consistent formatting, spacing, labels, and visual emphasis.

### Power Query (ETL)
- **Data import** – loading the Excel workbook into Power BI.
- **Data inspection and transformation** – reviewing column names, data types, and field consistency before analysis.
- **Power Query Editor** – applying and managing the data preparation steps used in the report's query.

Power Query is the data-preparation layer: it helps shape the source data before it is used by the model and visuals.

### DAX (Data Analysis Expressions)
DAX is used in Power BI to create measures and calculations that respond dynamically to slicers and visual filters. The report's KPI measures include:

- **Total Sales**
- **Average Sales**
- **No. of Items**
- **Avg Rating**

DAX measures are evaluated in the current filter context. For example, selecting a particular outlet location changes the context in which Total Sales and Average Sales are calculated, so the cards show values for that selection rather than remaining fixed at the overall total.

### KPI Cards
KPI cards surface the most important summary measures at a glance. They help users understand the current state of the selected data before exploring the more detailed charts.

### Slicers and Filters
Slicers provide an intuitive way to filter the report by product and outlet attributes. They support focused comparisons and make the dashboard useful for interactive exploration.

### Field Parameters
The report includes a parameter-style metric/field selector. Field parameters in Power BI can let report users switch which field or measure a visual displays, keeping the report flexible and reducing the need for multiple near-identical visuals.

### Visual Design
The report uses a combination of:
- KPI cards for headline metrics
- Donut charts for proportional breakdowns
- Bar charts for category and outlet comparisons
- A line chart for establishment-year comparisons
- A funnel visual for a segmented comparison
- A table-style visual for detailed metric inspection
- Slicers for interactive filtering

The goal is to make the report easy to scan while still allowing users to investigate the underlying segments.

## Project Workflow

1. **Understand the dataset** – reviewed the Excel data and identified the product, sales, rating, and outlet attributes.
2. **Load the data** – imported the workbook into Power BI Desktop.
3. **Prepare the data** – checked the fields and data types in Power Query so the columns could be used correctly in the model and visuals.
4. **Create measures** – built the core DAX measures used by the KPI cards and analysis.
5. **Build visuals** – selected charts suited to the questions: category comparisons, outlet breakdowns, and year-based comparisons.
6. **Add interactivity** – configured slicers and the metric/field selection control so users can explore different segments.
7. **Design and refine the report** – arranged the KPI cards, charts, and controls into a single dashboard experience.

## Key Takeaways

This project demonstrates how raw spreadsheet data can be transformed into an interactive business-intelligence report. It combines data preparation, DAX calculations, KPI design, visual storytelling, and interactive filtering to make product and outlet performance easier to explore.

The main value of the dashboard is not just displaying totals; it is allowing users to ask follow-up questions by changing the selected product category, fat-content group, outlet type, outlet size, or location tier and seeing the metrics update accordingly.

## Skills Demonstrated

`Power BI` · `DAX` · `Power Query` · `Data Cleaning` · `Data Transformation` · `Data Modelling` · `Data Analysis` · `KPI Development` · `Measures` · `Field Parameters` · `Slicers` · `Filters` · `Data Visualisation` · `Dashboard Design` · `Business Intelligence` · `Data Storytelling` · `Excel`

## Files

- [Blinkit Grocery Data.xlsx](/Data/BlinkIT%20Grocery%20Data.xlsx)    – source dataset.
- [Blinkit_Analysis_Dashboard.pbix](/Blinkit_Analysis_Dashboard.pbix) – Power BI report file.

## How to Explore

1. Download or clone this project repository.
2. Open `Blinkit_Analysis_Dashboard.pbix` in Power BI Desktop.
3. If Power BI prompts for the source file, point it to `BlinkIT Grocery Data.xlsx`.
4. Use the slicers and metric selector to explore the different product and outlet segments.

---

*Created as a Power BI data analysis project to practise turning structured retail data into an interactive and informative dashboard.*