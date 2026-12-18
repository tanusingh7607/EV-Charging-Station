# EV Charging Operations & Network Intelligence

An end-to-end data analytics project focused on evaluating EV charging station operations, network performance, utilization patterns, pricing, and location-based factors using SQL, Python, and Power BI.

## Project Overview

This project analyzes EV charging station data to understand operational efficiency, charging infrastructure availability, network performance, and utilization patterns.

The objective is to transform raw operational data into meaningful business insights that can support data-driven decisions related to station performance, infrastructure planning, and operational monitoring.

## Business Objectives

- Evaluate charging station utilization and operational performance.
- Compare performance across charging networks.
- Analyze station availability and out-of-service ports.
- Identify utilization patterns across hours, days, and months.
- Examine pricing patterns across different pricing types.
- Understand the relationship between external factors and station utilization.
- Identify stations requiring operational attention.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL Server | Data validation, querying, and business analysis |
| Python | Data cleaning, preprocessing, and exploratory data analysis |
| Pandas & NumPy | Data manipulation and analysis |
| Matplotlib & Seaborn | Exploratory data visualization |
| Power BI | Interactive dashboards and KPI reporting |

## Project Workflow

1. **Data Cleaning & Validation** – Examining data quality, missing values, duplicates, and consistency.
2. **SQL Analysis** – Performing exploratory, station, network, time, location, and pricing analysis.
3. **Python EDA** – Exploring distributions, patterns, relationships, and station-level performance.
4. **Power BI Development** – Building interactive dashboards to communicate operational and business insights.

## SQL Analysis

The SQL analysis covers:

- Exploratory Analysis
- Station Analysis
- Network Analysis
- Time-Based Analysis
- Location Analysis
- Pricing Analysis
- Data Cleaning & Validation

SQL concepts used include JOINs, CTEs, subqueries, aggregations, CASE statements, window functions, ranking, and date-based analysis.

## Python Analysis

Python is used for:

- Data cleaning and validation
- Exploratory data analysis
- Station-level performance analysis
- Utilization distribution analysis
- External factor comparisons
- Station segmentation
- Data visualization

## Power BI Dashboards

The Power BI report is organized into six analytical areas:

1. **Executive Overview** – Overall network and operational performance.
2. **Network Performance** – Comparison of charging networks by utilization, availability, and waiting time.
3. **Station Operations** – Station-level performance and operational priority analysis.
4. **Demand & Time Analysis** – Utilization patterns across hours, days, and time periods.
5. **Location & External Factors** – City, location type, weather, traffic, and event-related analysis.
6. **Pricing & Operations** – Pricing patterns and their relationship with operational metrics.

## Key Metrics

- Total Charging Stations
- Total Charging Ports
- Average Utilization Rate
- Port Availability Percentage
- Out-of-Service Percentage
- Estimated Average Waiting Time
- Average Session Duration
- Network-wise Performance
- Station Operational Priority

## Dataset

The dataset contains EV charging station observations with information about:

- Station and network details
- Geographic location
- Charger type and power output
- Total, available, occupied, and out-of-service ports
- Utilization and estimated waiting time
- Session duration and recorded pricing
- Weather, traffic, and local event conditions
- Date and time attributes

## Analytical Considerations

- Repeated station observations are considered when interpreting operational metrics.
- Port capacity and availability calculations account for repeated station snapshots.
- Estimated waiting time is treated as an estimate, not actual customer waiting time.
- Pricing analysis uses the recorded price field; its unit should not be assumed without confirmation.
- External factor comparisons are descriptive and do not establish causation.
- The dataset does not provide actual energy consumption or realized revenue.

## Project Goal

To demonstrate practical data analytics skills by combining SQL querying, Python-based analysis, and Power BI reporting to investigate EV charging infrastructure and operational performance.

---

**Author:** Tanu Singh  
**Focus:** Data Analytics | SQL | Python | Power BI
