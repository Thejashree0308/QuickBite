# Power Query Transformations

This document outlines the data cleaning and transformation steps performed in Power BI Power Query for the QuickBite Express recovery analytics project.

## fact_orders – Data Cleaning & Transformation

Removed duplicate records based on order_id

Converted order_timestamp to Date format and renamed it as order_date

Standardized categorical fields:

is_cancelled → Yes / No

is_cod → Yes / No

Replaced null values in monetary columns with 0:

subtotal_amount

discount_amount

delivery_fee

Created calculated column final_total_amount:

final_total_amount = subtotal_amount - discount_amount + delivery_fee


Ensured numeric data types for all amount-related columns

Validated that cancelled orders were retained for analysis but excluded later in revenue measures

Added derived column order_phase in the data model (DAX) for phase-based analysis

## fact_order_items – Data Cleaning & Transformation

Removed duplicate rows

Validated foreign keys (order_id, menu_item_id, restaurant_id)

Converted quantity and unit_price to numeric data types

Recalculated line_total after discount application

Removed rows with invalid or missing order_id

Retained only analytical columns required for item-level analysis

## fact_delivery_performance – Data Cleaning & Transformation

Removed duplicate records

Ensured numeric data types for:

actual_delivery_time_mins

expected_delivery_time_mins

distance_km

Removed rows with missing order_id

Validated delivery time values (no negative or zero durations)

Retained delivery performance metrics for SLA analysis

## fact_ratings – Data Cleaning & Transformation

Removed duplicate reviews based on order_id

Filtered out ratings associated with cancelled orders (joined temporarily with fact_orders)

Ensured numeric data types for:

rating

sentiment_score

Removed temporary merge columns after filtering

Retained review text for sentiment reference

Prepared table for rating and sentiment analysis

## dim_customer – Data Cleaning & Transformation

Removed duplicate customer records

Standardized city names (trimmed spaces, consistent casing)

Converted signup_date to Date format

Validated acquisition channel categories

Ensured one unique row per customer_id

## dim_restaurant – Data Cleaning & Transformation

Removed duplicate restaurant records

Standardized cuisine and partner type values

Converted avg_prep_time to numeric format

Standardized is_active field to Yes / No

Ensured one unique row per restaurant_id

## dim_delivery_partner – Data Cleaning & Transformation

Removed duplicate partner records

Standardized employment type and vehicle type

Converted avg_rating to numeric format

Standardized is_active field to Yes / No

Ensured one unique row per delivery_partner_id

## dim_menu_item – Data Cleaning & Transformation

Removed duplicate menu items

Standardized item categories

Converted price to numeric format

Standardized is_veg field to Yes / No

Ensured correct relationship with dim_restaurant

## Final Validation

All tables were validated against provided metadata

Referential integrity maintained across fact and dimension tables

No irreversible data loss introduced during transformations

Final model supports accurate filtering and aggregation across visuals