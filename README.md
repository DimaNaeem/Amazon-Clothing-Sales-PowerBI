# Amazon-Clothing-Sales-PowerBI
Power BI dashboard analyzing 20,000+ clothing orders: revenue, regions, discounts and delivery
# Amazon Clothing Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyzes 20,960 clothing orders (about $5.94M in revenue) to answer questions about sales, regions, discounts, customer reviews and delivery.

**Tools:** Power BI, DAX, Power Query

![Sales Overview](Amazon/images/01-sales-overview.png)

---

## Business Problem

A clothing retailer selling online wants to understand how its sales are doing and where it can improve. This dashboard helps a business team answer questions such as:

- How much revenue and how many orders do we have, and how do they change month to month?
- Which product categories, brands and regions bring in the most revenue?
- Do discounts bring in more orders, or only lower our revenue?
- Do customers who wait longer for delivery give lower ratings?
- How do customer age groups and devices affect orders and reviews?

This was my final portfolio project for the atomcamp Data Analytics bootcamp. The dataset was provided by the bootcamp and contains Amazon-style clothing orders for Men, Women, Kids and Baby products. I did all the cleaning, modelling, DAX and dashboard design myself.

---

## Dataset

| Item | Detail |
|---|---|
| Source | Amazon-style clothing sales dataset provided by the atomcamp bootcamp |
| Size | 20,960 orders, 18 columns |
| Period | July 2024 to June 2025 |
| Categories | Men, Women, Kids, Baby |
| Regions | Midwest, West, Northeast, South (US) |
| Main columns | order date, brand, category, price, quantity, discount %, final price, payment method, review rating, delivery days, region, customer age group, device type |

---

## Data Cleaning (Power Query)

| Step | What I did | Why |
|---|---|---|
| 1. Data types | Set text, number, whole number and date types for all 18 columns | So sums, averages and date calculations work correctly |
| 2. Duplicates | Removed about 20 duplicate rows using `order_id` | Each order should be counted once |
| 3. Missing values | Found 20 missing values in `delivery_days` and filled them with the average delivery time | These rows are about 0.1% of the data, so this does not change the results |

After cleaning, the dataset has **20,960 orders**.

### Data checks
- I checked 3 rows by hand: `price × quantity × (1 − discount ÷ 100)` matched `final_price` each time.
- Delivery days are spread almost evenly from 1 to 9 days (about 2,300 orders per day), and payment methods are almost equal. This suggests the dataset may be synthetic (made for training), so the findings should be treated as practice insights, not real business results.


---

## Data Model

I built a **star schema**: one fact table (`Amazon_sales`) linked to one date table (`Calendar`) with a one-to-many relationship on the date.

![Data model](Amazon/images/06-data-model.png)

**Why a Calendar table?** Power BI needs a full list of dates to calculate things like "previous month". I created it with DAX, based on the first and last order date:

```dax
Calendar =
VAR MinDate = MIN('Amazon_sales'[order_date])
VAR MaxDate = MAX('Amazon_sales'[order_date])
RETURN
ADDCOLUMNS (
    CALENDAR (MinDate, MaxDate),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "WeekNo", WEEKNUM([Date]),
    "Weekday", FORMAT([Date], "dddd"),
    "Quarter", "Q" & FORMAT([Date], "Q")
)
```

---

## Key DAX Measures

| Measure | What it answers | DAX |
|---|---|---|
| Total Revenue | How much did we sell? | `SUM('Amazon_sales'[final_price])` |
| Total Orders | How many orders? | `COUNTROWS('Amazon_sales')` |
| Avg Order Value | How much does a customer spend per order? | `DIVIDE([Total Revenue], [Total Orders])` |
| Average Rating | How happy are customers? | `AVERAGE('Amazon_sales'[review_rating])` |
| Avg Delivery Days | How long do deliveries take? | `AVERAGE('Amazon_sales'[delivery_days])` |
| Revenue per Customer | How much does each customer bring in? | `DIVIDE([Total Revenue], [TotalCustomers])` |
| High Rating % | What share of orders are rated 4 or 5? | `DIVIDE([Orders with High Rating], [Total Orders], 0)` |
| Revenue MoM % | Is revenue up or down vs last month? | `DIVIDE([Revenue MoM Change], [Revenue Previous Month], 0)` |

The full list of measures is in [`measures.dax`](Amazon/measures.dax).
---

## Dashboard Pages

The report has 5 main pages plus a tooltip page. Slicers (filters) let the user change the view by date, category, region, brand and age group.

### 1. Sales Overview
- KPI cards: total orders, revenue, products sold, average order value and average rating
- Revenue by category, monthly revenue trend, revenue by US region and payment method split
- A short summary text with values that update with the filters

### 2. Product Analysis
![Product Analysis](Amazon/images/02-product-analysis.png)
- Top 10 brands by revenue
- Top 10 sub-categories by quantity sold and revenue
- Category preferences by customer age group
- Bottom 10 sub-categories by low ratings (1-2 stars)

### 3. Review and Delivery Insights
![Review and Delivery Insights](Amazon/images/03-review-delivery.png)
- Orders by device type and device preferences by age group
- Average rating by age group
- Delivery speed (fast, medium, slow) and its link with ratings
- Revenue by region on a map

### 4. Discount Impact
![Discount Impact](Amazon/images/04-discount-impact.png)
- Orders, average order value, revenue and average rating at each discount level (0% to 25%)

### 5. Summary Analysis
![Summary Analysis](Amazon/images/05-summary-analysis.png)
- Summary tables and the key findings and recommendations (see below)

### Tooltip page
A hidden page that shows extra details when the user hovers over a chart.
