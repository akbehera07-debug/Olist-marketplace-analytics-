# Inside the Power BI report

## Data model

The model imports the eight MySQL tables and three query outputs (`04_rfm_segments_q1`, `04_rfm_segments_q2` and `06_sellers_q1`).

- `orders` links to `customers`, `order_items`, `order_payments` and `order_reviews`.
- `order_items` links to `products` and `sellers`.
- `products` links to `product_category_translation`.

## Main DAX measures

```dax
Total Revenue =
SUMX(
    'olist_ecommerce order_items',
    'olist_ecommerce order_items'[price] + 'olist_ecommerce order_items'[freight_value]
)

Total Orders = DISTINCTCOUNT('olist_ecommerce order_items'[order_id])

Avg Review Score = AVERAGE('olist_ecommerce order_reviews'[review_score])
```

Total Revenue here is price plus freight for all order statuses. The SQL revenue queries use different bases (payment value of delivered orders, or item price), so their totals do not match this card.

## Report pages

1. **Executive Summary**: revenue, orders, delivery days and late rate, with payment, category and status charts.
2. **Customer Intelligence**: RFM segment charts and table.
3. **Delivery Performance**: delivery days by state, late rate and review score.
4. **Category Details**: drill-through page for a product category.
5. **Seller Performance**: table and charts for the 50 sellers with the highest sales.

![Executive summary](image.png)
