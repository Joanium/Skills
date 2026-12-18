---
name: Annual Expense Reserve
description: Plan contributions for irregular household bills using each due date and current earmarked balance.
---

# Annual Expense Reserve

## Step by step

1. Collect expected amounts, due dates, already reserved funds and contribution dates. Keep exact bills and rough estimates visibly separate.

2. Build one row per future occurrence. Assign existing funds only once, including amounts in a shared savings pot earmarked for multiple bills.

3. For each bill subtract its assigned balance and count contribution dates before the payment must clear. Exclude deposits on uncertain same-day timing.

4. Divide each positive gap by the remaining contribution count. Round upward to cents and reduce the final contribution for any rounding excess.

5. Combine the rows by payday. Compare the busiest payday with available capacity and show any shortfall rather than smoothing it over a full year.

6. Return a contribution schedule, expected balances immediately before each withdrawal and the next recalculation date. Avoid making transfers.

## Worked example

> A $360 renewal is due after four paydays and I have $80 saved. A $120 fee is due after two paydays with nothing saved.

The renewal needs $280 more, or $70 each payday. The fee needs $60 on each of the first two paydays.

Reserve $130 on paydays one and two, then $70 on three and four. Contributions total $400 and the opening $80 covers the remaining portion of both bills.

| Payday | Renewal balance after contribution | Fee balance before withdrawal | Contribution this payday |
| --- | --- | --- | --- |
| 1 | $150 | $60 | $130 |
| 2 | $220 | $120 then pay fee | $130 |
| 3 | $290 | $0 | $70 |
| 4 | $360 then pay renewal | $0 | $70 |

## A case that changes the answer

When no payday remains, show the entire uncovered amount as an immediate gap. Dividing across later paydays would hide the missed deadline.

## Verify the result

Simulate each withdrawal in order. Every balance should stay nonnegative or display an explicit funding gap with its date.
