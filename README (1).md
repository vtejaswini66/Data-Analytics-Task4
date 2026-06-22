# DATA-ANALYST-INTERNSHIP-Task-4
Design an interactive dashboard for business stakeholders.

Project Overview

This project presents an interactive Power BI dashboard developed using the Product_Sales dataset. The dashboard helps analyze call center performance, product sales, and agent productivity through various KPIs and visualizations.

Objectives
Monitor overall call center performance.
Track product sales and conversion rates.
Analyze agent efficiency and effectiveness.
Provide interactive insights through filters and slicers.
Support data-driven decision-making.

Dataset Information

The dataset contains the following fields:

| Column Name | Description                                             |
| ----------- | ------------------------------------------------------- |
| AgentID     | Unique identifier for agents                            |
| CallID      | Unique identifier for calls                             |
| CustomerID  | Unique identifier for customers                         |
| PickedUp    | Indicates whether a call was answered (1 = Yes, 0 = No) |
| Duration    | Duration of the call                                    |
| ProductSold | Indicates whether a product was sold (1 = Yes, 0 = No)  |
| Agent_Name  | Name of the agent       |

Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

Total Calls
Calls Picked Up
Products Sold
Average Call Duration
Conversion Rate (%)

DAX Measures

Total Calls = COUNT(Product_Sales[CallID])

Calls Picked Up = SUM(Product_Sales[PickedUp])

Products Sold = SUM(Product_Sales[ProductSold])

Avg Duration = AVERAGE(Product_Sales[Duration])

Conversion Rate =
DIVIDE(
    SUM(Product_Sales[ProductSold]),
    COUNT(Product_Sales[CallID])
) * 100

Dashboard Visualizations
1. KPI Cards

Displays:

Total Calls
Calls Picked Up
Products Sold
Average Duration
Conversion Rate
2. Products Sold by Agent
Clustered Bar Chart
Compares sales performance across agents.
3. Calls Picked Up by Agent
Bar Chart
Shows call handling performance.
4. Average Call Duration by Agent
Column Chart
Helps evaluate agent efficiency.
5. Product Sales Distribution
Pie Chart
Shows Sold vs Not Sold percentage.
6. Duration vs Product Sold Analysis
Scatter Plot
Analyzes relationship between call duration and successful sales.
Interactive Features
Slicers
Agent Name
Product Sold Status
Call Picked Up Status
Navigation
Overview Page
Agent Analysis Page
Navigation Buttons for easy page switching
Dashboard Layout
Overview Page
KPI Cards
Product Sales Distribution
Products Sold by Agent
Agent Analysis Page
Call Pick-Up Performance
Average Call Duration
Scatter Analysis
Color Theme

A consistent professional theme is applied:

Blue for Sales Metrics
Green for Call Metrics
Neutral Background Colors
Consistent Font and Formatting
Key Insights
Identifies top-performing agents.
Measures sales conversion effectiveness.
Tracks call handling performance.
Highlights patterns between call duration and sales success.
Tools Used
Microsoft Power BI Desktop
DAX (Data Analysis Expressions)
CSV Dataset
