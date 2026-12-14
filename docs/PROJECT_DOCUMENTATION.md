# Project Documentation: Zomato Restaurant & Delivery Market Analysis

## 1. Overview

The **Zomato Restaurant & Delivery Market Analysis** project is a Business Intelligence solution built in **Power BI** (`zomato.pbit`). It provides an interactive view of restaurant distribution, customer engagement, and service availability across 43 cities in India.

## 2. Repository Structure

| File | Description |
| :--- | :--- |
| `zomato.pbit` | Power BI Template file containing the data model, relationships, DAX measures, and visual layout. |
| `Zomato Restaurant Analysis.png` | Exported snapshot of the main dashboard view. |
| `README.md` | High-level project summary, key insights, and setup instructions. |
| `docs/PROJECT_DOCUMENTATION.md` | Technical and functional documentation for the dashboard. |
| `LICENSE` | MIT License (2026 Harsh Kumar). |
| `CONTRIBUTING.md` | Guidelines for contributing to the repository. |
| `CODE_OF_CONDUCT.md` | Community standards and conduct expectations. |

## 3. Dashboard Architecture & Features

### Interactive Slicers
- **Country Slicer**: Filters the dataset by country (focused on India).
- **City Slicer**: Enables drill-down into specific cities such as New Delhi, Gurgaon, Noida, Faridabad, and Ghaziabad.

### Core KPIs & DAX Measures
- **Count of Restaurants**: Total number of restaurants matching the active filter context (8,652 overall).
- **Average Ratings**: Mean customer rating across filtered restaurants (2.77 stars overall).
- **Sum of Votes**: Total customer votes accumulated (1M+ overall).

### Visualizations
- **Geographic Map**: Plots restaurant density across 43 cities in India.
- **Service Segmentation Charts**: Pie and bar charts comparing **Online Delivery** (72% Yes / 28% No) and **Table Booking** (87% Yes / 13% No) availability.
- **Cuisine Performance Bar Chart**: Vertical bar chart comparing cuisines by restaurant count, total ratings, and total votes.

## 4. Usage Instructions

1. Install **Power BI Desktop** (Windows).
2. Double-click `zomato.pbit` or open it via **File > Open** in Power BI Desktop.
3. Supply the source dataset path if prompted by the template parameters.
4. Use the **Country** and **City** slicers to interactively filter all KPIs, maps, and charts.
