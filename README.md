# Amazon India Sales Dashboard

**Student** Nitturu Sreejitha · **Tool** Microsoft Excel · **Period** 1 January 2024 to 30 August 2026

## Project overview

How much recorded order value reached delivery, which products drove those sales, and where should management focus attention? The overview puts delivered sales and profit beside the status of every order. The detailed dashboard breaks those figures down by month, category, product, payment method, fulfillment method and shipping state.

![Amazon India dashboard overview](screenshots/dashboard.png)

[Open the Excel workbook](dashboard/Amazon_India_Dashboard.xlsx) · [View the one-page PDF](screenshots/dashboard.pdf) · [Download the original dataset](data/Amazon_Sales_Data_India.xlsx)

## Dataset and preparation

The source contains 10,000 order records and 13 fields across five categories, 25 products and ten shipping states. Each row has an order ID, order date, product and category, quantity, unit price, discount, sales, profit, payment method, fulfillment method, order status and shipping state.

- Checked the 13 source fields for missing entries and counted unique order IDs. All 10,000 IDs are distinct and all source fields are populated. Each row therefore contributes one order.
- Used the original sales and profit amounts. The workbook's Analysis_Date field represents the order date as an Excel date, and Month groups it by the first day of its calendar month. The original dataset is included separately.
- Counted every status in order volume. Included only delivered orders in sales, profit and units to avoid treating pending shipments, returns and cancellations as completed sales.

## KPI definitions

| Measure | Calculation within the selected category and year |
|---|---|
| Delivered sales and profit | Sum of Total_Sales_INR and Profit_INR respectively, for Delivered rows |
| Delivered profit margin | Delivered profit ÷ delivered sales |
| Total orders | Count of order records across all statuses |
| Delivered units | Sum of Quantity for Delivered rows |
| Average delivered order value | Delivered sales ÷ delivered order count |
| Status counts | Number of orders recorded as Delivered, Shipped, Returned or Cancelled |
| Return and cancellation rates | Returned or cancelled order count, respectively, ÷ total orders |
| Recorded order value by status | Sum of Total_Sales_INR for orders in that status |

The overview uses ₹ crore for headline sales and profit and ₹ lakh for chart axes. One crore equals 100 lakh.

## Key findings

1. Delivered sales reached **₹12.59 crore**, with **₹2.97 crore** in profit and a **23.59% margin**. July 2024 was the highest-sales month at **₹48.73 lakh**.
2. Electronics & Mobiles contributed **₹9.95 crore**, approximately **79.05%** of delivered sales. Laptop Backpack ranked first among individual products at **₹2.17 crore**.
3. Of **10,000** orders, **8,147** were delivered, **868** were shipped, **485** were returned and **500** were cancelled. Returns and cancellations together affected **9.85%** of order records.
4. UPI accounted for **₹6.34 crore**, just over half of delivered sales. Amazon FBA handled **7,054 orders** across all statuses and accounted for **₹8.72 crore** in delivered sales.
5. Maharashtra led with **₹2.42 crore** in delivered sales, followed by Karnataka at **₹2.01 crore**. Together they accounted for approximately **35.1%** of delivered sales.

## Recommendations

- Check stock availability for the leading electronics products before replenishment decisions. With nearly four-fifths of delivered sales in one category, a stockout there could have a material effect.
- Examine the 500 cancellations separately from the 485 returns. Record cancellation stage and return reason so the operations team can distinguish checkout issues, fulfillment delays and product complaints.
- Prioritize UPI checkout monitoring and review FBA capacity in Maharashtra and Karnataka. Compare payment failures and delivery times by state before committing additional resources.

## How to use the dashboard

Open **Overview** for six KPI cards and six charts. On **Complete Dashboard**, change **Category** in C5 and **Year** in K5. Both tabs recalculate from the same filtered figures. For example, selecting Electronics & Mobiles with All years gives ₹9.95 crore in delivered sales. Restore All Categories and All years for the full-period view.

Scroll down Complete Dashboard for category sales, profit and units, the top ten products, returns and cancellations, payment methods, fulfillment methods and state results. Orders contains the working rows. Calculations contains the formulas. Summary and Dashboard preserve the earlier pivot analysis.

## Limitations

The last year covers January through August. Compare matching months across years. Order status is a snapshot, so the 868 shipped orders could later change status. Refund amounts, status history, delivery times and payment failures are unavailable. Recorded value for returned or cancelled orders cannot establish the actual financial loss. The workbook formulas cover the 10,000 supplied rows.
