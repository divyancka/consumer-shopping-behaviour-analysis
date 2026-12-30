# Do Discounts and Subscriptions Increase Customer Spending?

A Power BI analysis of 3,900 customer records.

## Business context
A retailer wants to raise revenue per customer and decide whether its discounts and subscription programme are worth expanding.

## Questions
1. Which categories bring in the most revenue?
2. Do discounted purchases have a higher value?
3. Do subscribers spend or rate differently?
4. Who receives discounts and subscribes?

## Key findings
| Finding | Evidence | Recommendation |
|---|---|---|
| Clothing and Accessories drive revenue | 44.7% and 31.8% of $233K | Prioritise stock and marketing here, after checking margins |
| Discounts are not linked to larger purchases | $59.28 with vs $60.13 without | Test discounts on a random sample before expanding them |
| Subscribers do not spend more per purchase | $59.49 vs $59.87; rating 3.74 vs 3.75 | Review what the subscription is meant to achieve |
| No women receive discounts or subscribe | Men: 63% discounted, 40% subscribed. Women: 0% | Check eligibility rules and data collection |

## Data checks
- 3,900 rows: no blank values and no duplicate Customer IDs.
- Power Query: set data types and removed an unnamed index column.
- DAX: created the Age Group column and summary measures.

## Limitations
- The comparisons show association, not cause. Every subscriber received a discount, and only men did.
- There are no dates or costs, so trends and profit cannot be measured.
- The patterns suggest the data may be synthetic.

## Tools
Power BI Desktop, Power Query, DAX

## Files
- `Consumer_Shopping_Behaviour_Analysis_(1).pbix`: Power BI report
- `Screenshot (57).png`: dashboard screenshot

## Author
Divyanka Raj
