
# 📊 Sales Performance Analysis Report

## 📌 Problem Statement

The organization seeks to gain a comprehensive understanding of its sales operations by analyzing historical order data. The goal is to:

- Identify key performance drivers across regions, products, and customer segments.
- Track profitability and discount patterns.
- Uncover operational inefficiencies and potential revenue leakages.
- Enable strategic, data-driven decision-making for improved sales performance, customer satisfaction, and supply chain optimization.

This report transforms raw transactional data into actionable insights through clearly defined KPIs and visual analytics.

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Description |
|-----|-------------|
| 🧮 **Total Sales** | Sum of Sales across all orders. Measures revenue. |
| 💰 **Total Profit** | Sum of Profit. Helps gauge overall profitability. |
| 💸 **Total Discount Given** | Sum of Discount × Sales. Identifies revenue leakage due to promotions. |
| 📦 **Total Quantity Sold** | Total number of units sold (Quantity). |
| 🧾 **Total Orders** | Total count of unique Order IDs. Measures volume. |
| 🧮 **Average Order Value (AOV)** | Total Sales / Total Orders. Indicates order size. |
| 📈 **Profit Margin %** | (Profit / Sales) × 100. Shows profitability efficiency. |
| 📦 **Top 5 Selling Categories** | Categories contributing highest revenue. |
| 🏙️ **Top 5 States by Sales** | States driving most sales—geographic performance. |
| 📉 **Loss-Making Orders Count** | Orders with negative profit. |
| ⏱️ **Shipping Cost as % of Sales** | (Shipping Cost / Sales) × 100. Monitors fulfillment efficiency. |
| 🏷️ **High Discount Orders %** | % of orders where Discount > 0.2. Indicates aggressive pricing. |

---

## 📚 Domain Knowledge Summary

The dataset reflects retail e-commerce operations with a global footprint. It includes order-level transactional details such as:

- **Customer information**: ID, name, segment  
- **Order and shipment timelines**
- **Product hierarchy**: Category, Sub-category, Product Name
- **Geographic details**: City, State, Region, Country
- **Financial metrics**: Sales, Discount, Profit, Shipping Cost

### Key Context

- **Sales**: Gross revenue before discount.
- **Discount**: A % reduction in price; affects profitability.
- **Profit**: Net margin after cost of goods sold (COGS) and discount.
- **Shipping Cost**: Logistics expense impacting net profit.
- **Order Priority**: Proxy for urgency or business value.

### Business Implications

- High discounts can drive volume but erode margins.
- Shipping costs should be optimized relative to order value.
- Profit margins vary across products and customer segments.
- Timely shipping (measured by Order vs. Ship Date) impacts customer satisfaction.

---

## 📌 Key Observations

- **High Discounts**: Over 22% of orders had discounts greater than 20%, which might be impacting profit margins.
- **Loss-Making Orders**: 7,541 orders (about 30% of total) resulted in a loss, signaling the need to review pricing or discounting strategies.
- **Shipping Efficiency**: Shipping cost accounts for **10.70%** of total sales, which may require logistics optimization.

## 📚 Global Superstore Dashboard
![Global Superstore Dashboard](Dashboard_1.png)
## 📚 Product Analysis Dashboard
![Product Analysis Dashboard](Dashboard_2.png)