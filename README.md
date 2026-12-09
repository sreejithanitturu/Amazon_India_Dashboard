# Amazon India Sales Dashboard

Nitturu Sreejitha | Microsoft Excel

## Project overview

I built this Excel dashboard to see which products, categories and states contributed the most to Amazon India’s delivered sales. One choice I made was how to count orders. I used all 10,000 orders to calculate return and cancellation rates, but only the 8,147 delivered orders to calculate sales, profit and units sold.

![Amazon India dashboard overview](screenshots/dashboard.png)

[Open the Excel workbook](dashboard/Amazon_India_Dashboard.xlsx) · [View the one-page PDF](screenshots/dashboard.pdf) · [Download the original dataset](data/Amazon_Sales_Data_India.xlsx)

## Dataset and preparation

The dataset has 10,000 orders from 1 January 2024 to 30 August 2026. It has 13 columns covering order details, sales, profit, payment, fulfillment and shipping. The orders span 25 products across five categories and were shipped to ten states.
- I checked for blank cells and duplicate order IDs. All 13 columns were filled in, and each order ID appeared only once, so I could count each row as one order.
- I kept the sales and profit figures as given. I used Analysis_Date to store the order date in Excel’s date format and Month to group orders for the monthly chart. The original dataset is in the data folder.
- I counted all 10,000 orders when calculating return and cancellation rates. For sales, profit and units sold, I used only the 8,147 orders marked as delivered.

## How I calculated the KPIs

The category and year filters apply to all the figures below.

| Measure | How I calculated it |
|---|---|
| Delivered sales | Added up `Total_Sales_INR` for delivered orders |
| Delivered profit | Added up `Profit_INR` for delivered orders |
| Delivered profit margin | Delivered profit ÷ delivered sales × 100 |
| Total orders | Counted all orders, including shipped, returned and cancelled orders |
| Delivered units | Added up `Quantity` for delivered orders |
| Average delivered order value | Delivered sales ÷ number of delivered orders |
| Orders by status | Counted how many orders were delivered, shipped, returned or cancelled |
| Return rate | Returned orders ÷ total orders × 100 |
| Cancellation rate | Cancelled orders ÷ total orders × 100 |
| Order value by status | Grouped orders by status and added up `Total_Sales_INR` for each group |

The overview shows sales and profit totals in ₹ crore. The charts show rupee amounts in ₹ lakh (1 crore = 100 lakh).

## Key findings

1. Across the full period, delivered orders brought in ₹12.59 crore in sales and ₹2.97 crore in profit. The profit margin was 23.59%. July 2024 had the highest delivered sales of any month at ₹48.73 lakh.

2. Nearly ₹8 out of every ₹10 in delivered sales came from Electronics & Mobiles (₹9.95 crore). Looking at individual products, Laptop Backpack had the highest sales at ₹2.17 crore.

3. Of the 10,000 orders, 8,147 were delivered and 868 were still marked as shipped. Cancellations were slightly more common than returns: 500 orders were cancelled (5%) and 485 were returned (4.85%).

4. Customers used UPI for just over half of delivered sales (₹6.34 crore). On the fulfillment side, Amazon FBA handled 7,054 of the 10,000 orders.

5. Maharashtra had the highest delivered sales at ₹2.42 crore, followed by Karnataka at ₹2.01 crore. Together, these two states made up about 35% of delivered sales.

## Recommendations

- Electronics & Mobiles made up 79.05% of delivered sales. I’d check units sold for the leading products in this category before deciding what to restock. A high sales value can also come from a higher price per item.
- I’d look into the 500 cancellations and 485 returns separately. For cancellations, I’d want to know when customers cancelled. For returns, I’d check whether customers gave the same reason for a particular product.

## How to use the dashboard

1. Open the workbook in Excel and start on the Overview tab. It shows six key figures and six charts.
2. To filter the results, go to the Complete Dashboard tab. Choose a category in cell C5 and a year in cell K5. Both tabs update when you change either filter.
3. Try selecting Electronics & Mobiles and leaving the year on All years. The Overview tab should show ₹9.95 crore in delivered sales. To see the full dataset again, select All Categories and All years.

Scroll down the Complete Dashboard tab to see sales, profit and units by category, the top ten products by delivered sales, and the number of returns and cancellations. Further down, you can compare payment methods, fulfillment methods and sales by state.

To check a figure yourself, open Orders for the individual order records or Calculations for the formulas. The Summary and Dashboard tabs show my earlier work with pivot tables and charts.

## Limitations

The last year covers January through August. Compare matching months across years. Order status is a snapshot, so the 868 shipped orders could later change status. Refund amounts, status history, delivery times and payment failures are unavailable. Recorded value for returned or cancelled orders cannot establish the actual financial loss. The workbook formulas cover the 10,000 supplied rows.
