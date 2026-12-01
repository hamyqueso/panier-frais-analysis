# Core KPIs

1. Revenue: Sum of basket values for delivered orders, `SUM(IF [Status] = "delivered" THEN [Basket Value] END)`, $493,717.88.

2. Orders: Count of distinct order ids (all statuses), `COUNTD([Id])`, 11,106.

3. Customers: Count of customers who placed at least one order, `COUNTD([Customer Id])`, 2,664.

4. Average Basket: Avg basket_value per delivered order (null basket value rows excluded), `SUM(If [Status]= "delivered" THEN [Basket Value] END) / COUNTD(IF[Status] = "delivered" AND NOT ISNULL([Basket Value]) THEN [Id] END)`, $49.86.

5. Items delivered: Sum of item quanities for delivered orders, `SUM(IF [Status] = "delivered" THEN [Quantity] END)`, 159,917

6. Late Delivery Rate: Pct of delivery orders that arrived past their slot time, `COUNTD(IF [Status]="delivered" AND NOT ISNULL([Minutes Late]) THEN [Id] END)/ COUNTD(IF [Status]="delivered" THEN [Id] END)`, 9.76%.

7. Year-over-year growth: Pct revenue growth from 2023 to 2024 based on delivered orders, `(ZN([Revenue]) -(LOOKUP(ZN([Revenue]), -1))) / ABS(LOOKUP(ZN([Revenue]), -1))` (on yearly axis), +11.83%.

8. Month-over-month growth: Pct growth from Nov 2024 to Dec 2024, `(ZN([Revenue]) -(LOOKUP(ZN([Revenue]), -1))) / ABS(LOOKUP(ZN([Revenue]), -1))` (on monthly axis), -6.06%.

9. Category share of revenue: Pct share of revenue by category (using line revenue instead of basket value), `SUM([Line Revenue]) / TOTAL(SUM([Line Revenue]))`, Fruits and vegetables highest pct or total (19.63%), Meat and fish second (17.62%), Pantry third (14.84%).

10. Hub rank: Hubs ranked by revenue, `SUM(IF [Status] = "delivered" THEN [Basket Value] END)`, Paris Nord highest revenue ($159,606.82), Paris Sud ($132,360.53), Lyon($102,649.70), Lille ($73,872.11), Bordeaux ($25,228.72).

11. Frais+ share of revenue: Pct of revenue from customers with Frais+ membership, `[Revenue] / TOTAL([Revenue])` (by customer plan), 60.17% of revenue comes from customers with Frais+.

12. Repeat customer rate: Share of customers who have placed more than one order, `{ FIXED [Customer Id] : COUNTD([Id]) }` then `COUNTD(IF [Orders per customer] > 1 THEN [Customer Id] END) / COUNTD([Customer Id])`, 75.49% of customers are returning customers.
