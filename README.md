# EV Charging Operations & Network Intelligence

**An End-to-End Data Analytics Project | SQL Server • Python • Power BI**

An end-to-end analytics project focused on understanding EV charging infrastructure, station utilization, network performance, operational efficiency, pricing patterns, and location-based factors.

The project transforms raw EV charging station observations into structured analysis and interactive business intelligence reports to support data-driven operational decisions.

---

## 1. Business Problem

As electric vehicle adoption grows, charging network operators need visibility into station utilization, port availability, waiting times, and network-level performance.

This project explores operational questions such as:

- Which charging networks have higher station utilization?
- Where are charging ports unavailable or out of service?
- Which stations require operational attention?
- How does charging utilization vary by hour, day, and month?
- How do recorded prices differ across pricing types?
- How does utilization vary across cities and location types?
- What patterns are observed under different weather, traffic, and event conditions?

The goal is to convert these questions into measurable KPIs, SQL analysis, Python exploration, and Power BI dashboards.

## 2. Project Objectives

- Perform data cleaning and validation.
- Analyze charging station and network performance.
- Evaluate port availability and operational conditions.
- Identify station-level performance patterns.
- Explore time-based utilization trends.
- Compare recorded pricing across pricing categories.
- Examine location and external-factor relationships.
- Communicate findings through interactive dashboards.

## 3. Technology Stack

| Technology | Application |
|---|---|
| SQL Server | Data validation, querying, aggregation, and business analysis |
| Python | Data cleaning and exploratory analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Data modeling, DAX, KPI development, and dashboards |

## 4. Project Architecture

```text
Raw EV Charging Dataset
          |
          v
    SQL Server
          |
          v
Data Cleaning & Validation
          |
          v
Business-Focused SQL Analysis
          |
          v
      Python
          |
          v
Exploratory Data Analysis
          |
          v
      Power BI
          |
          v
Interactive Dashboards
          |
          v
Business Insights
```

## 5. Dataset Description

The dataset contains timestamp-based observations of EV charging stations.

**Key data categories:**

| Category | Important Fields |
|---|---|
| Station Information | station_id, station_name, network |
| Geography | city, state, latitude, longitude |
| Infrastructure | charger_type, power_output_kw |
| Port Operations | ports_total, ports_available, ports_occupied, ports_out_of_service |
| Utilization | utilization_rate, station_status |
| Waiting & Sessions | estimated_wait_time_mins, avg_session_duration_mins |
| Pricing | current_price, pricing_type |
| External Conditions | weather_condition, temperature_f, precipitation_mm |
| Traffic & Events | traffic_congestion_index, local_event |
| Time Attributes | timestamp, hour_of_day, day_of_week, month, is_weekend, is_peak_hour |

## 6. SQL Analysis

SQL Server was used to investigate data quality and answer business-focused questions.

**Analysis modules:**

| Module | Analytical Focus |
|---|---|
| Data Cleaning & Validation | Duplicate checks, missing values, data consistency |
| Exploratory Analysis | Overall dataset patterns and descriptive statistics |
| Station Analysis | Station utilization, waiting time, and operational performance |
| Network Analysis | Network comparisons and performance rankings |
| Time Analysis | Hourly, daily, and monthly utilization patterns |
| Location Analysis | City, state, and location-type comparisons |
| Pricing Analysis | Recorded price distribution and pricing categories |

**SQL concepts applied:
