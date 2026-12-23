# Logistics & Delivery Performance Analysis

An end-to-end logistics and delivery operations analysis project using **Microsoft Excel**, focused on evaluating delivery performance, identifying operational inefficiencies, and generating actionable business insights from 25,000 delivery records.

The project covers data cleaning, KPI calculations, PivotTable analysis, interactive dashboard development, and business recommendations to better understand delivery delays and operational performance.

## Dashboard Preview

<p align="center">
  <img src="./analysis%20and%20dashboard/Logistics%20project%20Dashboard.jpg"
       width="100%"
       alt="Logistics Performance Dashboard">
</p>
## Project Overview

The objective of this project is to analyze logistics operations across multiple delivery partners, regions, delivery modes, vehicle types, and weather conditions.

By examining delivery times, delays, customer ratings, and delivery costs, the analysis aims to identify the main factors affecting operational efficiency and customer satisfaction.

## Tools & Technologies

- **Microsoft Excel**
- PivotTables & PivotCharts
- Excel Formulas & Functions
- Data Cleaning & Preparation
- Interactive Dashboards
- Slicers & Data Visualization
- KPI Analysis

## Dataset Overview

The dataset contains **25,000 delivery records** with information covering:

- Delivery partners
- Package types and weights
- Vehicle types
- Delivery modes
- Geographical regions
- Weather conditions
- Actual and expected delivery times
- Delivery delays and delay categories
- Customer ratings
- Delivery costs

## Project Workflow

### 1. Data Cleaning & Preparation
- Reviewed and prepared the original delivery dataset.
- Organized and structured the data for analysis.
- Created calculated fields to evaluate delivery delays and categorize their severity.
- Prepared the cleaned dataset for KPI calculations and further analysis.

### 2. KPI Analysis

Calculated key operational performance indicators, including:

- Total Deliveries
- Late Deliveries
- Delivery Delay Rate
- On-Time Delivery Rate
- Average Delivery Time
- Average Late Delay
- Average Delivery Cost
- Average Customer Rating

### 3. Exploratory Data Analysis

Used PivotTables to investigate delivery performance across different dimensions:

- Delivery partner performance
- Regional delivery performance
- Weather impact on delivery delays
- Delivery mode efficiency
- Vehicle and package type performance
- Customer ratings and delivery costs

### 4. Interactive Dashboard

Developed an interactive Excel dashboard to present the main operational KPIs and findings through visualizations.

The dashboard includes:
- KPI cards for overall delivery performance.
- Average late delay by delivery partner.
- Average late delay by geographical region.
- Average late delay under different weather conditions.
- Delivery status distribution.
- Interactive slicers for filtering by region, delivery partner, delivery mode, and vehicle type.

### 5. Business Findings & Recommendations

Identified several operational patterns and improvement opportunities:

**Weather Conditions Impact Delivery Performance**
- Stormy and rainy conditions recorded the highest average late delays, at 3.88 and 3.28 hours respectively.
- Recommended introducing weather-based delivery time buffers and proactive customer notifications.

**Express Deliveries Have a Significant Performance Gap**
- Approximately 65% of express deliveries were late.
- Express deliveries also recorded the lowest average customer rating.
- Recommended reviewing delivery commitments and improving dispatch prioritization for express orders.

**Faster Delivery Modes Are Not Necessarily Faster**
- Average actual delivery times were remarkably similar across delivery modes, despite different delivery promises.
- Same-day deliveries had a higher average cost than standard deliveries without a meaningful improvement in actual delivery time.
- Recommended reviewing dispatch procedures, service differentiation, and pricing.

**Delivery Partner Performance Is Relatively Similar**
- Average late delays across delivery partners ranged from approximately 2.87 to 3.02 hours.
- No delivery partner demonstrated a significant overall advantage across the analyzed metrics.
- Recommended evaluating partners using additional operational factors rather than relying on average delay alone.

**Most Late Deliveries Are Not Severe**
- Most late deliveries fell into the minor or moderate delay categories.
- Severe delays represented approximately 2.2% of all deliveries.
- Recommended implementing alerts for severe delays and investigating their underlying causes.

## Key Dashboard Metrics

| Metric | Result |
|---|---:|
| Total Deliveries | 25,000 |
| Late Deliveries | 5,466 |
| Late Delivery Rate | 21.9% |
| Average Late Delay | 2.94 hours |
| Average Customer Rating | 3.67 / 5 |
| Average Delivery Cost | 507 EGP |

## Project Structure

```text
logistics-delivery-performance-analysis/
│
├── data/
│   ├── raw/
│   │   └── Delivery_Logistics.csv
│   │
│   └── processed/
│       └── Delivery_Logistics_fixed.csv
│
├── analysis and dashboard/
│   ├── Logistics_Analysis.xlsx
│   ├── Logistics project Dashboard.pdf
│   └── Logistics project Dashboard.jpg
│
└── README.md
```

## Key Takeaways

This project demonstrates the use of Microsoft Excel to transform raw operational data into meaningful business insights.

It highlights how data cleaning, KPI analysis, exploratory analysis, and interactive dashboards can help identify performance gaps, understand operational challenges, and support data-driven business decisions.
