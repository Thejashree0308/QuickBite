# QuickBite Express – Crisis Recovery Analytics Dashboard
Project Overview

QuickBite Express is a Bengaluru-based food-tech startup that connects customers with nearby restaurants and cloud kitchens. In mid-2025, the company faced a major operational and reputational crisis caused by food safety issues at partner restaurants and prolonged delivery outages during the monsoon season. This resulted in customer churn, declining orders, lower satisfaction scores, and partner attrition.

This project analyses QuickBite’s post-crisis data to generate actionable insights that support recovery strategies across customers, operations, and partnerships. A multi-page Power BI dashboard was built to help leadership monitor performance, identify risks, and track recovery progress.

## Objectives

Identify customer segments impacted by the crisis and potential recovery opportunities

Analyse order trends across different phases (pre-crisis, crisis, recovery)

Evaluate delivery performance and SLA compliance across cities

Assess cancellation behaviour and operational bottlenecks

Monitor customer feedback, ratings, and sentiment

Support data-driven decisions for customer retention and restaurant partnerships

## Dataset Description

The analysis is based on a star-schema model consisting of the following tables:

Fact Tables

fact_orders – order transactions, revenue, cancellations, payment mode

fact_order_items – item-level order details

fact_delivery_performance – delivery times, expected SLA, distance

fact_ratings – customer ratings, reviews, sentiment scores

Dimension Tables

dim_customer – customer demographics and acquisition details

dim_restaurant – restaurant information, cuisine type, partner type

dim_delivery_partner – delivery partner details

dim_menu_item – menu item attributes

All datasets were cleaned and transformed in Power Query before modeling.

## Data Cleaning & Transformation

Removed duplicates and invalid records

Standardized text fields (case, trimming, cleaning)

Converted data types (dates, numeric fields, categorical flags)

Handled cancelled orders by excluding them from revenue calculations

Created derived columns such as final_total_amount and order_phase

Ensured referential integrity across all fact and dimension tables

## Data Model

Star schema design with fact tables connected to relevant dimensions

One-to-many relationships from dimension tables to fact tables

Single-direction filtering to avoid ambiguity

All relationships validated against provided metadata

Key Measures (DAX)

Total Revenue

Total Orders

Average Order Value

Cancellation Rate (%)

Cancelled Orders

SLA Compliance (%)

Average Rating

Total Reviews

All measures were tested across slicers and visuals to ensure correct filter context.

## Dashboard Pages
Page 1: Executive Overview

Purpose: High-level snapshot for leadership

KPI cards: Total Revenue, Total Orders, Cancellation Rate, Average Rating, SLA Compliance

Order distribution by city

Orders trend by year

Interactive slicers for city, restaurant, and order phase

Page 2: Customer & Order Analysis

Purpose: Understand customer behaviour and demand patterns

Orders by order phase (pre-crisis, crisis, recovery)

Customer distribution by city and acquisition channel

Ratings and sentiment overview

Revenue contribution analysis

Page 3: Operations & Delivery Performance

Purpose: Identify operational inefficiencies

SLA Compliance (%) by city

Cancelled orders by city

Delivery time vs distance analysis

Operational filters for city, restaurant, delivery partner, and order phase

## Key Insights

SLA compliance remains below optimal levels across all cities, indicating systemic operational issues

Cancellation rates increased significantly during the crisis period

Customer ratings declined sharply during service disruptions but show early signs of recovery

Certain cities and restaurant partners consistently perform better, making them critical for long-term retention

Delivery delays have a strong correlation with order cancellations

## Recommendations

Prioritize SLA improvements through delivery partner optimization and route planning

Focus retention campaigns on high-value customers affected during the crisis

Strengthen partnerships with high-performing restaurants

Use real-time sentiment monitoring to detect early warning signals

Implement targeted city-level recovery strategies instead of uniform interventions
## Tools & Technologies

Power BI

Power Query (M)

DAX