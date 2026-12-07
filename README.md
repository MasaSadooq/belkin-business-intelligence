# Belkin Business Intelligence | From Data to Decisions

## Project Overview

An end-to-end Business Intelligence and predictive analytics project analyzing the pricing, sales rank, and market performance of three Belkin products.

The project combines descriptive, predictive, and prescriptive analytics to support data-driven sales, marketing, pricing, and strategic business decisions.

## Products Analyzed

- Belkin Thunderbolt 4 Docking Station
- Belkin Charging Station for Laptops
- Belkin Wireless Charger Stand

## Dataset

Historical Amazon product data collected using the Helium 10 Chrome Extension, covering August 2024 to August 2025.

Key variables:

- Date and time
- Amazon Best Sellers Rank
- Current selling price
- Manufacturer's list price
- Discount percentage
- Weekday and weekend indicators

## Tools and Technologies

- Microsoft Power BI
- Power Query
- DAX
- Orange Data Mining
- Helium 10
- Machine Learning
- CSV Data Processing

## Project Methodology

### 1. Data Collection and Preparation

- Extracted historical product data from Amazon.
- Removed duplicate records and handled missing values.
- Standardized data types and combined product datasets.
- Created calculated columns, discount categories, and analytical measures.

### 2. Descriptive Analytics

Developed Power BI visualizations to analyze:

- Historical sales rank trends
- Seasonal product performance
- Pricing and discount patterns
- Weekday versus weekend performance
- Comparative product performance

### 3. Predictive Analytics

Developed machine learning models using Orange to predict whether a product's sales rank would improve the following day.

Models evaluated:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Random Forest

Logistic Regression was selected as the final model based on the reported model comparison.

### 4. Prescriptive Analytics

Translated descriptive and predictive findings into actionable business recommendations concerning:

- Marketing budget allocation
- Product-specific pricing strategies
- Seasonal promotional campaigns
- Discount optimization
- Product prioritization

## Key Business Findings

| Product | Key Finding | Proposed Strategy |
|---|---|---|
| Thunderbolt 4 Docking Station | Stronger performance in October and November | Targeted seasonal and weekday campaigns |
| Laptop Charging Station | Stable performance with moderate discounts | Prioritize marketing investment and test 5–10% discounts |
| Wireless Charger Stand | Strong holiday performance and discount sensitivity | Seasonal gifting campaigns and targeted discounts |

## Model Evaluation

The Logistic Regression confusion matrix reported:

- 1,062 evaluated observations
- 572 correct predictions
- Approximately 53.9% classification accuracy

The model was more effective at identifying non-improvement cases than improvement cases.

Predictive results should therefore be interpreted alongside descriptive insights rather than used as a standalone decision-making tool.

## Business Value

The project supports decision-making for:

- Brand managers
- Sales and marketing managers
- Product managers
- Company executives

Potential applications include campaign planning, pricing strategy, product positioning, and resource allocation.

## Data Governance and Risk Management

The project also evaluates:

- Ethical and responsible data usage
- Data privacy and security
- Legal and platform compliance
- Data integrity and transparency
- Cybersecurity risks and mitigation strategies

## Project Files

- `masa bi final.pbix` — Power BI dashboard
- `orangeFinal.ows` — Predictive analytics workflow
- `Belkin_DailyAgg.csv` — Aggregated daily data
- `Belkin_Predictions.csv` — Model prediction results
- Three original product datasets
- `From Data to Decisions - BI.pptx` — Full project presentation

## Limitations and Future Improvements

- Data is limited to Amazon and a one-year period.
- Direct competitor data is not included.
- Sales rank is a proxy for product popularity, not actual sales volume or revenue.
- Predictive performance requires further improvement and validation.
- Future work could incorporate additional marketplaces, competitor benchmarking, and automated performance alerts.

## Skills Demonstrated

- Business Intelligence
- Data Analytics
- Data Visualization
- Predictive Modeling
- Business Analysis
- Strategic Decision-Making
- Data Governance
- Risk Management

## Author

Masa Saddouq

Data Science & Artificial Intelligence

Academic Business Intelligence Project | 2025

This is an independent academic case study and is not affiliated with Belkin.
