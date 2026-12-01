# Panier Frais Analysis
Data Analysis of fictional grocery delivery service Panier Frais


[Link to Tableau Viz](https://public.tableau.com/app/profile/jonathan.cheung4526/viz/PanierFrais/Dashboard1)

![Overview Dashboard Screenshot](https://github.com/hamyqueso/panier-frais-analysis/blob/main/screenshots/overview.png)

## Key Findings

* Revenue increased 11.8% from 2023 to 2024, but revenue per delivery decreased by 3% over the same time span.
* The percentage of orders increased by 15.8% from 2023 to 2024.
* Active customers increased by 40.2%.
* 60.2% of customers are enrolled in the Frais+ membership plan.
* Repeat customer orders account for 94.7% of total revenue.
* The delivery time slots that had the highest percent of late deliveries were 08:00-10:00 (11.7%) and 16:00-18:00 (11.1%).  Traffic was the most common reason for late deliveries.
* Bordeaux had the second highest late delivery rate (11.2%) among the five hubs while only account for 5.2% of the total orders.

## Data
* The data was broken up into six tables: orders, order_lines, customers, hubs, slots, and late_deliveries.
* Late_deliveries was folded into the orders table.
* The basket_value from the orders table was used to determine revenue for the majority of the project. Reasons are outlined in the decisions section.

![Data Model Screenshot](https://github.com/hamyqueso/panier-frais-analysis/blob/main/screenshots/model.png)

## Recommendations

* Customers are more likely to place multiple orders if enrolled in the Frais+ plan instead of the standard plan (98.5% vs 89.0%) and repeat customers account for 94.7% of total revenue. If we were to offer the Frais+ Plan at a discount to new users we could increase the number of repeat orders, and thus increase revenue. To check this we can analyze the percentage of customers placing repeat orders and see if that increases with an increase of Frais+ members.  Potentially the % revenue may not increase due to the fact that many standard members are still placing multiple orders.
* Of the five hubs, the hub in Bordeaux has the second highest late delivery rate (11.2%) while also having the lowest percentage of orders (5.2%). While traffic is the most common reason for delays in Bordeaux, there are a high number of driver shortages and van breakdowns for the number orders placed.  In Bordeaux we may need to find a new way to deliver orders to customers, either by using a new driving service or hiring dedicated drivers on our own. By doing so we may see a reduction in late orders moving forward. One other potential reason for the high number of late deliveries is the fact that the Bordeaux hub was opened in March of 2024, one year and two months after the other four hubs.
* The delivery time slots with the highest number of delays are 08:00-10:00 (11.7%) and 16:00-18:00 (11.2%), most likely due to higher traffic during high work commute times.  Interestingly, there are no orders delivered in the two latest time slots. We may be able to reduce the overall number of late deliveries by reducing the number of deliveries in slot 1 and 5, either by offering another time slot before the 08:00 time slot or by dissuading customers from ordering at those time with higher delivery fees. By doing this we could see the overall count of late deliveries decrease. However, the rate of late deliveries during those two time slots is unlikely to change.

## Decisions

* All tables were checked for duplicate ids. There were 40 duplicate rows in the orders table; these were removed to avoid double counting orders for revenue calculations.
* Order statuses were cleaned to remove typos and extra whitespace. After cleaning only 4 statuses remained: delivered, cancelled, failed, refunded.
* 170 rows in orders had missing basket_values. These were left intentionally blank as to not affect revenue calculations with incorrect basket values. During revenue per order calculation these rows were omitted.
* The basket_value column served as the source of revenue for the model because the basket_value column most likely had other data (such as discounts) that were not found in the order_lines table.
* One graphic, the line revenue % by category, used the order_lines table because the product categories were only found in the order_lines table.
* 88 customer rows had missing city names. These were filled with 'Unknown' and are included in the model.
* The late deliveries table was folded into the orders_table using the order_id field as the link. The values provided by late_deliveries were used to calculate late deliveries by hub.
* A final note about the revenue data: Because there was a discrepancy between the orders table and order_lines table on revenue calculations, we were forced to choose one as the true source of revenue. In the future I would recommend reconciling these two revenue sources so that either could be used to calculate revenue. This would allow us to fill any missing basket_values from the orders table using a calculation from the order_lines table.

## Interview script

**What problem did you work on, and for whom?**

This project was completed for management at the grocery delivery service, Panier Frais. The goal of this project was to provide revenue and order data to the decision makers and offer recommendations to assist with business decisions.

**What data did you use, and what are its limits?**

The data I used had several tables (orders, order_lines, customers, hubs, slots). All tables other than orders did not need to be cleaned. Orders had 40 duplicate rows and 11 different order statuses. The duplicates were removed and statuses were normalized which resulted in the table having 4 distinct statuses.  170 rows are missing basket_values and 88 customers are missing cities; these missing cities were given the "Unknown" label. late_deliveries was folded into the orders table.

**How did you go about it, and why that way?**

Most of the work done was through the use of calculated fields in Tableau. These fields were named to be clear and return the desired values. Several of the values were derived by using Tableau's sheets.  Data cleaning was done using python prior to importing into Tableau.

**What did you find? Give the key number.**

Revenue increased by 11.83% from 2023 to 2024. 60.17% of revenue came from customers with the Frais+ plan.  The slots with the highest rate of late deliveries are 08:00-10:00 (11.17%) and 16:00-18:00 (11.15%). The most common reason for late deliveries was traffic (331 incidents, 981 total).  One suggestion I rejected for my dashboard was the combined hub sheet. I found that it was easier to visualize the separate hubs' revenue, orders, and late delivery rate when the sheets were separated.

**How do you know it is right?**

Values were checked using python to ensure that calculated values using Tableau were outputting the correct numbers.

**With one more day, what would you do?**

I would like to look into how much the Frais+ membership costs and what benefits it gives a customer (i.e. free delivery, discounted products, etc.). This may change the recommendation which offered a discount to new customers to incentivize signing up for a premium membership.

**What did you hand to an AI assistant, and what did you check yourself?**

I had the AI assistant help with data cleaning in python based on my own observations of the data. I also used it to assist me in creating calculated fields in Tableau.

