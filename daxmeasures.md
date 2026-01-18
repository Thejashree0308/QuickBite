# DAX Measures

## Total Orders
```DAX
Total Orders =
COUNT(fact_orders[order_id])
Total Revenue
DAX
Copy code
Total Revenue =
SUMX(
    FILTER(fact_orders, fact_orders[is_cancelled] = "No"),
    fact_orders[final_total_amount]
)