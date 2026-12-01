# Data Cleaning

## Initial observations and cleaning decisions

- `orders` has 11,146 rows and 11,106 unique order IDs. Inspecting the repeated IDs showed 40 exact duplicate rows, which will be removed.
- `orders.status` has 11 raw spellings that differ by capitalization or surrounding spaces. Normalize these with `strip()` and `lower()` to get four consistent categories.
- Every order ID in `order_lines` exists in `orders`; all hubs and slots are referenced by orders.
- `delivery_date`, `opened_date`, and `signup_date` are ISO date strings and should be parsed as datetimes.
- Slot `start_time` and `end_time` values are already `HH:MM` strings with no date, so parse them directly as times.
- `orders.basket_value` and `customers.city` contain missing values. Keep these missing for now rather than guessing replacement values or dropping otherwise valid rows.

## Cleaning Results
* The `orders` dataframe now contains 11,106 rows after removing 40 duplicates.
* `orders.status` now shows only 4 distinct values: delivered, cancelled, failed, refunded.
 * `orders.basket_value` has 170 missing values. For now, we will keep the missing values but there is a way to calculate the missing values from data found in `order_lines`
* `customers.city` has 88 missing values out of 3380 rows.
 * `late_deliveries` was folded into the `orders` table. `orders` now includes columns for `minutes_late` and `late_reason` and the length of `order` remains at 11,106 rows.

## Model Notes
1.  How many distinct order statuses are left after cleaning?
There are 4 distinct order statuses after cleaning. delivered (10,053 rows), cancelled (561 rows), failed (265 rows), and refunded (227 rows).  This field was trimmed and changed to lowercase to make all fields uniform

2. How many orders have no basket value, and what does your model show for them?
There are 170 orders with missing basket values. They are shown as null in Tableau, therefore not counted in revenue calculations

3. How many rows does each table have once it is clean?
Hubs 5, Slots 7, Customers 3,380, Orders 11,106, and Order lines 95,047. Orders still has the same number of rows after folding in the late_deliveries dataframe. 

4. What cardinality does your tool set on each relationship?
Each relationship between tables is a one-to-many. One customer per order, one hub per order, one slot per order, serveral order_lines for a single order.  

5. How many customers have no city, and how will they appear in visuals?
88 customers have no city data. I have created a new column in Tableau to fill any null values with "Unknown".
Used this code to fill the null cities: `IFNULL([City], "Unknown")`

6. How do the orders split into basket bands?
6,210 rows between 40 and 80, 3,762 rows below 40, 964 rows 80 or above, and 170 null rows. Used this code to create bands in Tableau: 
`IF(ISNULL([Basket Value])) THEN "Null"
ELSEIF([Basket Value] < 40) THEN "Under 40"
ELSEIF [Basket Value] < 80 THEN "Between 40 and 80"
ELSE "80 and over"
END`

## Questions to Answer

* Who is seeing this report? Most likely management, people that need information to make decisions to help the company succeed in the future.
* How is revenue moving from year to year and month to month?
* What cities are producing the most revenue?
* What product categories are producing the most revenue?
* What is the breakdown of revenue based on customer plans (standard vs. Frais+)?
* Which cities are producing the most revenue?
* What hubs are the busiest? And which ones have the most late deliveries?
* What are the causes of the late deliveries and what time do the late deliveries occur?