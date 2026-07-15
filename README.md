# Blinkit Sales Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-F2CC0C?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4)
![License: MIT](https://img.shields.io/badge/License-MIT-green)

Interactive Power BI dashboard analyzing sales, product mix, and outlet performance for a retail dataset.

## Overview

This dashboard breaks down retail sales across product categories and outlet types, so you can see what's selling and where without digging through raw data. Built to practice Power BI data modeling and DAX.

## Dashboard Screenshot

![Dashboard overview](images/dashboard-overview.png)

## Problem Statement

Retail teams need a quick way to see which products and outlets are driving sales without digging through raw transaction data. This dashboard puts that into KPI cards, category breakdowns, and outlet comparisons on one page.

## Dataset

- 8,523 item-level records (per dashboard item count)
- Fields: Item Type, Item Fat Content, Outlet Size, Outlet Location Type, Outlet Type, Outlet Establishment Year, Sales, Rating

## Key KPIs

| KPI | Value | Description |
|---|---|---|
| Total Sales | $1.20M | Sum of sales across the filtered dataset |
| Average Sales | $141 | Mean sales value per item |
| Item Count | 8,523 | Number of items in the current filter context |
| Average Rating | 3.9 | Mean customer rating |

## Tech Stack

Power BI Desktop, DAX, Power Query

## Key Features

- KPI cards for total sales, average sales, item count, and average rating
- Category breakdown by item type and fat content
- Outlet comparison across size, location tier, and establishment year
- Pivot table for outlet-type-level detail
- Four interactive slicers with cross-filtering across all visuals

## Data Model

The dashboard uses a Power BI data model, with DAX measures behind the KPI cards and visuals so they stay consistent as filters and slicers change.

## Key Business Insights

- Supermarket Type1 drives the majority of revenue ($787.55K of $1.20M total), far ahead of Grocery Store, Type2, and Type3 outlets
- Sales by outlet establishment year peak around 2015–2018 (~$205K) before declining, so outlet age alone isn't a reliable predictor of performance
- Tier 3 locations lead in total sales ($472.13K), ahead of Tier 2 and Tier 1

## Project Structure

```
blinkit-sales-analytics/
├── BLINKIT_DASHBOARD_FINAL.pbix
├── images/
│   └── dashboard-overview.png
├── README.md
├── LICENSE
└── .gitignore
```

## How to Run

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
2. Open `BLINKIT_DASHBOARD_FINAL.pbix`
3. Interact with the slicers and visuals directly — no additional setup required

## Author

Sanchit Dangi
[github.com/sanchitdangi](https://github.com/sanchitdangi) · sanchitdangipcm@gmail.com
