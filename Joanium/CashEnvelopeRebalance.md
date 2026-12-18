---
name: Cash Envelope Rebalance
description: Redistribute remaining discretionary spending across categories while preserving a fixed total until the next reset.
---

# Cash Envelope Rebalance

## Step by step

1. Ask for the reset date, category allocations, posted spending, pending purchases and amounts the user has designated as protected.

2. Reconcile category totals to the available discretionary pool. Remove duplicate pending and posted transactions and account for cash already withdrawn but unspent.

3. Calculate each remaining amount as allocation less committed spending. Keep negative categories visible and distinguish genuine overspending from a misclassified item.

4. Estimate minimum remaining needs by category. Only consider amounts above those needs and outside protected categories as possible transfer sources.

5. Use the user's priority order to cover gaps. Show each proposed transfer in both the source and destination and recalculate the remaining daily pace.

6. Provide before and after balances, unresolved gaps and a simple spending checkpoint. Treat changes as planning entries unless the user explicitly requests action.

## Worked example

> Food has $20 remaining but needs $50. Entertainment has $45 and needs $10. Transport has $15 protected. Can I rebalance?

Food needs $30 more. Entertainment can release up to $35. Move $30 in the plan from entertainment to food.

The new balances are $50 food, $15 entertainment and $15 transport. Both original and revised totals equal $80. Only $5 is above the stated needs.

| Category | Before | Planning transfer | After |
| --- | --- | --- | --- |
| Food | $20 | +$30 | $50 |
| Entertainment | $45 | −$30 | $15 |
| Transport | $15 | $0 | $15 |

## A case that changes the answer

If a $12 entertainment booking is pending in addition to the $10 need, only $23 can move. Show the residual $7 food gap.

## Verify the result

Verify every transfer sums to zero across categories and protected amounts remain intact. Never count a category shift as new income.
