# Email Metrics Dashboard

**Tableau Desktop • Tableau Public • SQL • Google BigQuery • Data Preparation • Data Visualization • Calculated Fields • Rank Calculations • Interactive Filters**

[English](Email-Metrics.md) | [Українська](Email-Metrics.uk.md)

## 📌 Project Overview

**The goal of this project** is to create an interactive dashboard for analyzing email campaign performance, evaluating email open and click-through rates, and comparing campaign results across different countries.

The dashboard allows users to:

- evaluate email campaign performance using Open Rate, Click Rate, and CTOR metrics;
- track changes in key performance metrics over time;
- compare email campaign results across countries;
- identify countries with the highest number of sent emails;
- compare individual country metrics with average values;
- explore results for selected periods and countries using interactive filters.

## 📌 Dashboard Preview

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/.73867364/viz/EmailMetrics_17932724043460/EmailMetrics)

![Email Metrics Dashboard](screenshots/email-metrics-dashboard.png)

## 📌 Data Preparation

The data source is Google BigQuery. An SQL query was used to retrieve the number of sent, opened, and clicked emails by date and country.

Email activity data was combined with account count information using `UNION`. The resulting data was then aggregated using `SUM`.

[View SQL Query](sql/email-metrics.sql)

The prepared data was exported in CSV format and connected to Tableau Desktop.

The main dimensions are:

- `Date` — date;
- `Country` — country.

The main measures are:

- `Accounts` — number of accounts;
- `Sent` — number of emails sent;
- `Opens` — number of emails opened;
- `Clicks` — number of link clicks.

## 📌 Email Performance Metrics

Three calculated fields were created to evaluate email campaign performance:

| **Metric** | **Formula** | **Description** |
|---|---|---|
| **Open Rate** | `SUM([Opens]) / SUM([Sent])` | Percentage of sent emails that were opened. |
| **Click Rate** | `SUM([Clicks]) / SUM([Sent])` | Percentage of sent emails that resulted in link clicks. |
| **CTOR** | `SUM([Clicks]) / SUM([Opens])` | Percentage of opened emails that resulted in link clicks. |

Additional calculated fields were created to represent the remaining percentage up to 100% for the donut charts: `1 - [Open Rate]`, `1 - [Click Rate]`, and `1 - [CTOR]`.

All three metrics were formatted as percentages.

## 📌 Visualization Development

| **Visualization** | **Development Method** | **Analytical Purpose** |
|---|---|---|
| **Open Rate** | A donut chart created by overlaying two pie charts using `Dual Axis`. The colored segment represents Open Rate, while the neutral segment shows the remaining percentage up to 100%. The metric value is displayed in the center. | Visually represents the percentage of opened emails among all emails sent. |
| **Click Rate** | A donut chart built using the same approach. | Shows the percentage of sent emails that resulted in link clicks. |
| **CTOR** | A donut chart built using the same approach. | Shows the percentage of opened emails that resulted in link clicks. |
| **Date** | Three separate line charts for Open Rate, CTOR, and Click Rate, arranged vertically. Data is displayed at the daily level. The `YEAR([Date])` date breakdown and color coding distinguish trends for 2020 and 2021. A vertical reference line separates the two years, and average reference lines are added to compare performance. | Allows users to track changes in key metrics over time, compare trends between years, and assess deviations from average values. |
| **Country** | A country comparison visualization featuring four metrics: number of emails sent, Open Rate, CTOR, and Click Rate. Horizontal bar charts, sorting, and average reference lines are used. The `RANK()` function and `IF` conditional logic highlight the five countries with the highest number of sent emails. | Allows users to compare email volume and engagement performance across countries, identify countries with the highest number of sent emails, and compare their metrics with average values. |

## 📌 Dashboard Layout and Interactivity

All visualizations are combined into a single **Email Metrics** dashboard.

The layout is organized as follows:

- three donut charts displaying the main email performance metrics are placed at the top;
- three charts showing metric trends over time are positioned below;
- a country performance comparison is placed to the right of the time series charts.

Two interactive filters were added:

- **Date** — analysis period, displayed as a range slider;
- **Country** — country, selected from a dropdown list.

The filter panel can be collapsed and expanded using the `Show/Hide` button, allowing more space for the visualizations.

The dashboard features a dark background, contrasting labels, and a consistent color palette. Chart sizes, fonts, titles, and element positions were adjusted to create a cohesive layout.

## 📌 Results

An interactive dashboard was created for comprehensive email campaign performance analysis. It combines the key Open Rate, Click Rate, and CTOR metrics with time series trends and country-level comparisons.

The combination of volume metrics, percentage-based performance indicators, ranking calculations, and interactive filters allows users to evaluate campaign effectiveness, identify differences across countries, and track changes in key metrics over time.

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/.73867364/viz/EmailMetrics_17932724043460/EmailMetrics)
