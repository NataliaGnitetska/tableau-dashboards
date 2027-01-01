# Session Analysis Dashboard

**Tableau Desktop • Tableau Public • SQL • Google BigQuery • Data Preparation • Data Visualization • Calculated Fields • Quick Table Calculations • Interactive Filters**

[English](Session-Analysis.md) | [Українська](Session-Analysis.uk.md)

## 📌 Project Overview

The goal of this project was to create an interactive dashboard for analyzing web sessions, exploring traffic characteristics, and identifying patterns in website visits.

The dashboard allows users to:
- analyze session distribution by browser, traffic channel, country, device, and operating system;
- explore the geographical distribution of website visits;
- track changes in session volume over time;
- compare the contributions of different traffic channels and continents to total sessions;
- explore results in greater detail using interactive filters.

## 📌 Dashboard Preview

[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/.73867364/viz/SessionAnalysis_17930819020550/SessionAnalysis)

![Session Analysis Dashboard](screenshots/session-analysis-dashboard.png)

## 📌 Data Preparation

Google BigQuery was used as the data source. SQL was used to join the `Session Params` and `Session` tables to retrieve web session information and traffic sources.

[View SQL Query](sql/session-analysis.sql)

The prepared dataset was exported in CSV format and connected to Tableau Desktop.

A calculated field named `Session count` was created in Tableau using the following formula:

```tableau
COUNT([Ga Session ID])
```

This metric was used as the basis for all visualizations to compare the number of sessions across different dimensions.

## 📌 Session Structure Analysis

Six visualizations were created to explore the main characteristics of web traffic: browsers, traffic channels, countries, devices, languages, and operating systems.

| Metric | Visualization Type and Implementation | Analytical Purpose and Findings |
|---|---|---|
| **Browser** | **Treemap** — rectangles of different sizes, with their area representing the number of sessions. Browser names and numerical labels were added. | Comparing browser popularity and identifying the largest traffic segments. Chrome accounted for the highest number of sessions. |
| **Channel** | **Packed Bubbles** — bubbles of different sizes representing the number of sessions by traffic channel. | Identifying the main traffic sources and comparing their contributions. Organic Search generated the most sessions, followed by Paid Search and Direct. |
| **Country** | **Filled Map** — a geographical map with countries shaded according to the number of sessions. Numerical labels were added. | Exploring the geographical distribution of the audience and identifying countries with the highest activity. |
| **Device** | **Pie Chart** — a pie chart showing session distribution by device type. Quick Table Calculation → Percent of Total was used for labels. | Comparing the shares of Desktop, Mobile, and Tablet sessions and evaluating the traffic distribution across devices. |
| **Language** | **Bar Chart** — a bar chart sorted by the number of sessions. | Comparing language popularity among users and identifying the most common languages. English accounted for the highest number of sessions. |
| **Operating System** | **Pie Chart** with labels showing the percentage of total sessions (Percent of Total). | Analyzing the shares of different operating systems and comparing their representation in the overall traffic structure. |

Visualization types were selected according to the nature of the metrics: charts with differently sized elements were used to compare categories, a map to explore geographical distribution, and pie charts with percentage values to analyze traffic composition.

## 📌 Time Series Analysis

**Area Charts** were used to analyze changes in traffic over time. The date dimension was set to a daily level of detail, making it possible to track fluctuations in session volume and changes in traffic composition by day.

| Metric | Visualization Type and Implementation | Analytical Purpose and Findings |
|---|---|---|
| **Session Dynamic** | **Area Chart** — showing the total number of sessions by day. | Identifying trends, recurring fluctuations, and unusual activity peaks. The chart reveals clear weekly seasonality and sharp traffic spikes. |
| **Channel Dynamic** | **Area Chart** — showing the absolute number of sessions by traffic channel, with color differentiation. | Comparing traffic volumes across channels and examining changes in their activity over time. |
| **Channel Dynamic (% of Total)** | **100% Stacked Area Chart** — Quick Table Calculation → Percent of Total was used to display each channel's share of total daily sessions. | Analyzing changes in traffic composition independently of its overall volume. For example, on December 8, sessions increased proportionally across channels without significant changes in their shares. |
| **Continent Dynamic** | **Area Chart** — showing the absolute number of sessions by continent, with color differentiation. | Comparing traffic volumes across geographical regions and examining changes in their activity over time. |
| **Continent Dynamic (% of Total)** | **100% Stacked Area Chart** — Quick Table Calculation → Percent of Total was used to display each continent's share of total daily sessions. | Analyzing changes in the geographical composition of traffic and identifying how the contribution of individual continents changes independently of the total number of sessions. |

Combining absolute values with Percent of Total makes it possible to distinguish between changes in overall traffic volume and changes in its composition.

## 📌 Interactive Dashboard Development

All 11 visualizations were combined into a single dashboard titled **Session Analysis**.

The dashboard layout places visualizations describing session characteristics at the top, followed by time series charts. This arrangement provides a transition from an overview of the audience and traffic sources to an analysis of how they change over time.

Consistent formatting was applied across the dashboard, including chart sizes, titles, labels, colors, borders, and legend placement.

**Interactivity**

Seven filters were added:
- **Date** — date range;
- **Browser**;
- **Channel**;
- **Continent**;
- **Country**;
- **Device**;
- **Operating System**.

Filters were configured to apply across all worksheets using the same data source. They were placed in a separate panel with dropdown lists and an **Apply** button to apply selected values. A **Show/Hide** button was added to allow users to collapse and expand the filter panel.

The **Use as Filter** feature was also applied to enable interaction between visualizations: selecting elements in one chart automatically filters related charts. This allows users to move from an overall overview to exploring specific categories, such as an individual country or device type.

## 📌 Results

An interactive analytical dashboard containing 11 visualizations was created to explore web session characteristics and their changes over time. Combining different chart types, absolute and relative metrics, filters, and interactive features enables traffic analysis at both an overall and segment level.

[**View the Interactive Dashboard on Tableau Public**](https://public.tableau.com/app/profile/.73867364/viz/SessionAnalysis_17930819020550/SessionAnalysis)

