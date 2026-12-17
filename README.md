# Amazon India Sales Dashboard

**Student:** Tathagata Bhowmick 
**Tool used:** Microsoft Excel  
**Dataset:** Amazon Sales Data India.xlsx

## 1. Project summary

This project analyses Amazon India sales data and presents the results in a clear dashboard for a non-technical business manager. The dashboard is designed to show overall sales and profit, product and category performance, order status, payment methods, fulfilment methods, and state-wise business performance.

The purpose is to help the manager quickly identify what is performing well, where sales are coming from, and which areas may need attention.

## 2. Dataset

The dataset contains **10,000 records and 13 columns**.

- **Date range:** 1 January 2024 to 30 August 2026
- **Order information:** Order ID and order date
- **Product information:** Category, product, quantity, unit price, and discount percentage
- **Financial information:** Total sales (INR) and profit (INR)
- **Business information:** Payment method, fulfilment method, order status, and shipping state

The dataset contains 10,000 unique Order IDs. No missing values, duplicate rows, or duplicate Order IDs were found during the initial checks.

## 3. Data preparation

The following checks and preparation steps were used:

- Checked the dataset for blank or missing values.
- Checked for duplicate rows and duplicate Order IDs.
- Checked that the order date field is recognised as a date and that sales, profit, quantity, unit price, and discount fields use suitable numeric formats.
- Used the provided sales, profit, quantity, order status, payment, fulfilment, category, product, and state fields to build PivotTables and charts.
- Kept the original dataset unchanged and used PivotTables/PivotCharts for analysis.

### Treatment of cancelled and returned orders

Cancelled and returned orders were kept in the dataset so that the dashboard can report the full order-status picture. They were shown separately from delivered and shipped orders rather than being silently removed.

The dataset records sales values for cancelled and returned orders, while their profit values are zero. Therefore, the overall sales total should be described as **recorded sales in the dataset**, not automatically as completed or retained revenue. The dataset does not provide a separate refund or recovered-revenue field, so the exact financial value lost through returns and cancellations cannot be calculated from these columns alone.

## 4. KPI definitions

The following measures can be calculated in Excel using the dataset:

- **Total Sales** = Sum of `Total_Sales_INR`
- **Total Profit** = Sum of `Profit_INR`
- **Total Orders** = Count of unique `Order_ID`
- **Total Units Sold** = Sum of `Quantity`
- **Average Order Value (AOV)** = Total Sales ÷ Total Orders
- **Profit Margin %** = Total Profit ÷ Total Sales × 100
- **Return Rate %** = Returned Orders ÷ Total Orders × 100
- **Cancellation Rate %** = Cancelled Orders ÷ Total Orders × 100

### Dataset totals

| KPI | Result |
|---|---:|
| Total recorded sales | ₹15,57,89,893.89 |
| Total profit | ₹3,31,67,008.49 |
| Total orders | 10,000 |
| Total units | 24,926 |
| Average order value | ₹15,578.99 |
| Profit margin | 21.29% |
| Returned orders | 485 (4.85%) |
| Cancelled orders | 500 (5.00%) |

## 5. Dashboard preview



`![Amazon India Sales Dashboard](C:\Users\TATHAGATA\OneDrive\Pictures\Screenshots\Amazon India Dashboard.png)`

## 6. Key findings

The following findings are calculated from the supplied dataset:

1. **Electronics & Mobiles is the largest sales category.** It generated approximately **₹12.36 crore**, or **79.32% of total recorded sales**, making it the strongest category by sales and profit.
2. **UPI is the leading payment method.** It contributed approximately **₹7.85 crore**, equal to **50.40% of recorded sales**, and generated the highest total profit among the payment methods.
3. **Amazon (FBA) is the leading fulfilment method.** It accounted for approximately **69.02% of recorded sales** and **70.54% of orders**.
4. **Maharashtra is the top state by sales and profit.** It generated approximately **₹2.96 crore**, around **18.97% of total recorded sales**.
5. **Most orders are marked as delivered.** There are **8,147 delivered orders (81.47%)**. The dataset also contains **868 shipped (8.68%)**, **485 returned (4.85%)**, and **500 cancelled orders (5.00%)**.
6. **Laptop Backpack is the top product by recorded sales**, contributing approximately **₹2.65 crore**.

## 7. Recommendations

1. **Prioritise stock planning for Electronics & Mobiles.** Since this category contributes the largest share of sales and profit, maintain suitable inventory and monitor product-level demand to avoid stock-outs.
2. **Continue monitoring UPI performance.** UPI is the leading payment method, so the business should keep the payment experience reliable while continuing to support other payment options.
3. **Review fulfilment performance regularly.** Amazon (FBA) contributes the largest share of sales and orders. Compare delivery experience, operating cost, returns, and profit across all fulfilment methods before making changes.
4. **Use Maharashtra as a benchmark market.** Review what is driving its strong performance and check whether similar approaches can be applied in other states.
5. **Investigate returned and cancelled orders.** Review the reasons behind these orders and track them over time. Additional refund and cancellation-cost data would help estimate the actual revenue impact.

## 8. How to use the dashboard

Use the dashboard's available slicers and filters to explore the data by the fields included in the report, such as:

- Order date
- Category
- Order status
- Payment method
- Fulfilment method
- Shipping state

Selecting a filter updates the connected PivotTables and PivotCharts, provided the slicers have been connected to the relevant PivotTables through **Report Connections**.

## 9. Limitations

- The dataset covers the period from 1 January 2024 to 30 August 2026 only.
- The data is limited to the fields supplied in the Excel workbook.
- No separate refund amount, return reason, cancellation reason, delivery cost, or customer satisfaction field is provided.
- Since cancelled and returned orders have sales values recorded but zero profit, the total sales figure should not be interpreted as net retained revenue.
- The findings describe this dataset and should not be treated as proof of future performance.

---
