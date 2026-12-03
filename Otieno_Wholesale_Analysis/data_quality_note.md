# DATA QUALITY NOTE: OTIENO WHOLESALE, AUG TO SEP 2026

**Source:** `otieno_orders.xlsx`, sheet "Orders". Original file kept unchanged.

**Rows received:** 185. **Rows analysed:** 174.

**Removed:** 5 blank rows, 6 duplicate orders.

**Corrected:** County names standardised (17 spellings to 10 counties); 57 prices converted from text.

**Kept but flagged:** 3 returns (negative quantity); 4 orders with no county, labelled Unknown.

**Confirmed with client:** Order count, customer count and net revenue.

**Limits:** Two months of data only. Seasonal patterns cannot be ruled out.

## At-Risk Customer Rule

Customers are classified using their August and September revenue:

- **Lapsed:** August revenue is greater than zero and September revenue is zero.
- **Declining:** September revenue is greater than zero but less than 50% of August revenue.
- **Active:** All other customers.

This rule helps identify customers who have stopped ordering or significantly reduced their spending.

## Findings

### Finding 1: 11 customers are slipping away, costing KES 1.38M a month

**Evidence:** Based on August and September, 8 customers placed no September order, while 3 reduced their spending by more than half.

**So what:** Call the 8 lapsed accounts this week, starting with the largest.

### Finding 2: September looked flat only because three accounts grew

**Evidence:** Based on August and September, the top 3 customers hold 62% of September revenue.

**So what:** Losing one of these customers would hurt more than all 11 at-risk accounts together.

### Finding 3: Mombasa carries the most revenue at risk

**Evidence:** Based on August and September, KES 370,900 of August revenue in Mombasa is now lapsed or declining.

**So what:** A single visit to Mombasa's lapsed accounts covers a quarter of the risk.

## Data Limitation

Only two months of data (August and September) are available. Seasonal patterns cannot be ruled out. Comparing the same months from last year would help.