# retail-sales-dashboard

A Power BI dashboard analyzing e-commerce sales, products and customers built as personal project

## Pages
- **Sales Analysis** — sales, orders, quantity, average order value, discount
  and shipping cost, with trends by month and breakdowns by state, category,
  brand, order status and payment mode
- **Product Analysis** — 2,000 products across 7 categories and 33 brands,
  with price, rating, stock, discount band and top 10 products by sales and
  by quantity
- **Customer Analysis** — 40,000 customers by age group, gender, tier, state
  and registration month, with top customers by spending

## Question
Which products, states and customer segments drive the most sales, and where
should the business focus to grow revenue?

## Data
250,000 orders across 40,000 customers and 2,000 products.

## Method
- Built a data model connecting Sales, Products, Customers and Date tables
- Wrote DAX measures for sales, spending, order counts and averages
- Built three linked, filterable dashboard pages with slicers throughout

## Key findings

**Customers**
- The Platinum tier drives ~94% of all customer spending (₹445.5 Cr), against
  ₹23.2 Cr for Gold and ₹5.4 Cr for Silver
- The 26–35 age group is the largest segment, at 35% of customers (14,059)
- Uttar Pradesh has the most customers (5,218), ahead of Haryana and Rajasthan
- The top customer, Aditya Yadav, spent ₹8.90 lakh across 9 orders

**Products**
- Electronics drives 72.6% of total sales (₹344 Cr), far ahead of Home (₹57 Cr)
  and Sports (₹38 Cr)
- HP is the top-selling brand (₹75.5 Cr, 15.9% of sales), just ahead of Noise
  and boAt
- By value, the best-selling product is a Samsung Mobile (₹3.12 Cr); by units,
  a different Samsung Mobile model (275 units)
- 76 products have fewer than 50 units in stock, including two with only 10

**Sales**
- 2025 is the only complete year in the data and the highest-selling year
  (₹228.3 Cr); March 2026 is the single highest month (₹19.91 Cr)
- Uttar Pradesh leads state revenue (₹61.87 Cr, 13% of sales)
- UPI is the leading payment method (51.4% of orders), ahead of COD (32.8%)
- 80.1% of orders were delivered; cancelled, returned, shipped and processing
  each account for roughly 5%

## Recommendations
- Focus retention and upsell efforts on Platinum customers aged 26–45, who
  spend about ₹1.45 lakh on average versus ₹41,000 for customers over 45
- Look at upgrading Silver customers, who are 15% of the base but only 1% of
  spending
- Review the 76 low-stock products, starting with the two at only 10 units,
  to avoid lost sales on fast movers

## Tools
Microsoft Power BI — data modeling, DAX, interactive dashboards


![Sales Analysis Dashboard](sales-analysis.png)
<img width="1212" height="692" alt="Screenshot 2026-09-20 180110" src="https://github.com/user-attachments/assets/2651aa43-0c1f-496f-a68b-f8b0041b15f7" />

<img width="1212" height="691" alt="Screenshot 2026-09-20 180054" src="https://github.com/user-attachments/assets/71414317-74f3-41e0-a22c-1f0af75f28b9" />

<img width="1215" height="697" alt="Screenshot 2026-09-20 180040" src="https://github.com/user-attachments/assets/c48c0e74-65be-4640-8521-edcd61b567c3" />
