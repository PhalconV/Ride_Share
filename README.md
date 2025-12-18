# Ride-Share Data Cleaning & Analysis Report

## Project Overview

**Project Name:** Ride-Share Data Cleaning & Analysis
**Objective:** Analyze city ride-share data to uncover patterns in rider behavior, trip durations, and station usage. This project focuses on cleaning messy datasets, performing exploratory data analysis (EDA), and generating actionable insights to inform operational improvements.

## 1. Dataset Description

**Source:** A friend. Funny? A friend shared it
**Number of Rows/Columns:** 50,000 Rows and 10 Columns
**Key Columns:**

| Column Name          | Description                                 |
| -------------------- | --------------------------------------------|
| `ride_id`            | Unique identifier for each ride             |
| `subscriber_type`    | Categories of subscription types            |
| `bike_id`            | Unique identifier for each bike             |
| `bike_type`          | Types of bikes available for hiring         |
| `start_time`         | Timestamp of ride start                     |
| `start_station_id`   | Unique identifier for each start station    |
| `start_station_name` | Name of the station where ride started      |
| `end_station_id`     | Unique identifier for each end station      |
| `end_station_name`   | Name of the station where ride started      |
| `duration_minutes`   | Time in minutes for how long ride last      |
| ...                  | ...                                         |



## 2. Business Problem

The city transportation department aims to:

* Identify high-demand stations and time periods
* Optimize operational efficiency and resource allocation
* Identify underlying factors for long durations

**How it influences data cleaning:**

* Inconsistent station names affect station-level aggregation → name standardization
* Missing subscriber types and station id which doesn't pose threat to the analysis → Drop missing values
* Inconsistent subscriber types affects subscriber types aggregation and members type generation → Switch to duration in minutes as alterntive

---

## 3. Data Cleaning Workflow

### 3.1 Handling Missing Values

* Identified missing values in `subscriber_type`, `start_station_id`, `end_station_id`
* Strategies:

  * All missing values were dropped

### 3.2 Duplicates

* There were no duplicates in the dataset

### 3.3 Correcting Data Types

| Column             | Original Type | Corrected Type | Reason                         |
| ------------------ | ------------- | -------------- | ------------------------------ |
| `start_time`       | object        | datetime       | Needed for time-based analysis |
| `duration_minutes` | object        | timedelta/int  | Enables trip duration analysis |

### 3.4 Standardizing Values

* Replaced `/` with `&` in station names
* Replaced `@` with `&` in station names
* Used Regex to manage spaces between values in station names
* Generated `member_type` based on duration of ride

---

## 4. Exploratory Data Analysis (EDA)

### 4.1 Trip Duration

* Average trip duration: `39.01 minutes`

### 4.2 Station Analysis

* Top 10 most used start and end stations
* Heatmap showing station activity by hour/day

### 4.3 Temporal Trends

* Ride demand by hour of day
* Seasonal/Monthly trends


---

## 5. Key Insights

* Station `11th & Congress & The Texas Capitol` is the busiest.
* Average trip duration peaks at `3am` on `sunday`
* Data cleaning improved reliability of trip duration and station usage metrics

---

## 6. Recommendations

* Increase bike availability at `11th & Congress & The Texas Capitol`.
* Encourage off-peak usage through promotions
* Standardize data entry for station names and subscriber type to reduce inconsistencies

---

## 7. Tools & Technologies

* Python (Pandas, NumPy, Matplotlib, Seaborn, and Numpy)
* Jupyter Notebook
* Git & GitHub for version control

---


## 8. Conclusion

This project demonstrates my ability to:

* Clean and preprocess messy ride-share datasets
* Perform insightful exploratory analysis
* Communicate actionable findings clearly
* Use Python and data visualization tools effectively
* Document my findings
