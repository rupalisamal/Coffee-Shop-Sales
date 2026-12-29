# Coffee Shop Sales Analysis: Questions and Answers

**Data:** January to June 2023 | **Transactions:** 149,116 | **Items sold:** 214,470 | **Total revenue:** $698,812.33

## Q1. How do sales vary by day of the week and hour of the day?

| Day | Transactions | Revenue ($) |
|---|---|---|
| Monday | 21,643 | 101,677.28 |
| Tuesday | 21,202 | 99,455.94 |
| Wednesday | 21,310 | 100,313.54 |
| Thursday | 21,654 | 100,767.78 |
| Friday | 21,701 | 101,373.00 |
| Saturday | 20,510 | 96,894.48 |
| Sunday | 21,096 | 98,330.31 |

| Hour | Transactions | Revenue ($) |
|---|---|---|
| 6 AM | 4,594 | 21,900.27 |
| 7 AM | 13,428 | 63,526.47 |
| 8 AM | 17,654 | 82,699.87 |
| 9 AM | 17,764 | 85,169.53 |
| 10 AM | 18,545 | 88,673.39 |
| 11 AM | 9,766 | 46,319.14 |
| 12 PM | 8,708 | 40,192.79 |
| 1 PM | 8,714 | 40,367.45 |
| 2 PM | 8,933 | 41,304.74 |
| 3 PM | 8,979 | 41,733.10 |
| 4 PM | 9,093 | 41,122.75 |
| 5 PM | 8,745 | 40,134.31 |
| 6 PM | 7,498 | 34,286.20 |
| 7 PM | 6,092 | 28,446.68 |
| 8 PM | 603 | 2,935.64 |

**Insight:** Sales are fairly even across the week. Monday has the highest revenue and Saturday the lowest. The time of day matters much more than the day.

## Q2. Are there any peak times for sales activity?

**Answer:** Yes. The peak is from **8 AM to 10:59 AM**, with 10 AM the busiest hour ($88,673.39). These three hours bring in about **36.7%** of total revenue.

**Recommendation:** Schedule more staff and keep enough stock ready during the morning rush.

## Q3. What is the total sales revenue for each month?

| Month | Revenue ($) |
|---|---|
| January | 81,677.74 |
| February | 76,145.19 |
| March | 98,834.68 |
| April | 118,941.08 |
| May | 156,727.76 |
| June | 166,485.88 |
| **Total** | **698,812.33** |

**Insight:** February is the lowest month (it also has the fewest days). Revenue then rises every month, and June is about 104% higher than January.

## Q4. How do sales vary across different store locations?

| Store | Transactions | Revenue ($) | Average bill ($) |
|---|---|---|---|
| Hell's Kitchen | 50,735 | 236,511.17 | 4.66 |
| Astoria | 50,599 | 232,243.91 | 4.59 |
| Lower Manhattan | 47,782 | 230,057.25 | 4.81 |

**Insight:** The three stores perform almost equally. Hell's Kitchen earns the most, while Lower Manhattan has the fewest transactions but the highest average bill.

## Q5. What is the average price/order per person?

| Metric | Value |
|---|---|
| Average bill per transaction | $4.69 |
| Average items per transaction | 1.44 |
| Average price per item sold | $3.26 |

**Note:** The data has no customer ID, so each transaction is treated as one person.

## Q6. Which products are the best-selling in terms of quantity and revenue?

**Top 5 product types by quantity**

| Product type | Quantity |
|---|---|
| Brewed Chai tea | 26,250 |
| Gourmet brewed coffee | 25,973 |
| Barista Espresso | 24,943 |
| Brewed Black tea | 17,462 |
| Hot chocolate | 17,457 |

**Top 5 product types by revenue**

| Product type | Revenue ($) |
|---|---|
| Barista Espresso | 91,406.20 |
| Brewed Chai tea | 77,081.95 |
| Hot chocolate | 72,416.00 |
| Gourmet brewed coffee | 70,034.60 |
| Brewed Black tea | 47,932.00 |

**Insight:** Brewed Chai tea sells the most units, but Barista Espresso earns the most money.

## Q7. How do sales vary by product category and type?

| Category | Quantity | Revenue ($) | Share of revenue |
|---|---|---|---|
| Coffee | 89,250 | 269,952.45 | 38.6% |
| Tea | 69,737 | 196,405.95 | 28.1% |
| Bakery | 23,214 | 82,315.64 | 11.8% |
| Drinking Chocolate | 17,457 | 72,416.00 | 10.4% |
| Coffee beans | 1,828 | 40,085.25 | 5.7% |
| Branded | 776 | 13,607.00 | 1.9% |
| Loose Tea | 1,210 | 11,213.60 | 1.6% |
| Flavours | 10,511 | 8,408.80 | 1.2% |
| Packaged Chocolate | 487 | 4,407.64 | 0.6% |

**Insight:** Coffee and Tea together give about two thirds of revenue. Among product types, Barista Espresso leads in revenue, while Green beans ($1,340.00) is the lowest.

## Recommendations
1. Focus staffing and stock on the 8 AM to 11 AM rush.
2. Offer combo deals (drink + bakery item) to raise the average bill.
3. Test afternoon offers to increase sales after 11 AM.
4. Keep top products (espresso, chai, brewed coffee, hot chocolate) always available.
