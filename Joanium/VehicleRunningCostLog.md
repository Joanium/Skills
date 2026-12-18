---
name: Vehicle Running Cost Log
description: Calculate fuel consumption and operating cost per distance from odometer readings, receipts and periodic expenses.
---

# Vehicle Running Cost Log

## Step by step

1. Choose one vehicle, distance unit, currency and period. Request dated readings, fuel volumes, prices and full versus partial fill status. Mask registration identifiers.

2. Sort by odometer and date. Investigate decreasing readings or duplicates. Establish a full tank as the opening boundary and a later full tank as the closing boundary.

3. Subtract odometer readings for distance. Sum fuel purchased after the opening fill through the closing fill, including intermediate partial purchases.

4. Divide fuel volume by distance and multiply by 100 for litres per 100 km. Compute fuel spend per distance separately so price changes remain visible.

5. Allocate period costs such as parking permits and servicing using an explicit time basis. Show actual cash payments separately from averaged ownership costs.

6. Return interval rows, distance-weighted totals and missing records. Label a fuel-only rate clearly if insurance, maintenance or other ownership costs were omitted.

## Worked example

> I filled up at 10,000 km, added 15 L for $24 and filled again at 10,500 km with 25 L for $40.

The interval covers 500 km. The two purchases total 40 L and $64, giving 8 L per 100 km and $0.128 per km in fuel.

A $36 parking cost covering the same interval brings included spending to $100 or $0.20 per km. Other ownership costs remain outside this figure.

| Interval entry | Distance or volume | Amount included | Treatment |
| --- | --- | --- | --- |
| Opening reading | 10,000 km | $0 | Establish baseline |
| Partial purchase | 15 L | $24 | Include in current interval |
| Closing purchase at 10,500 km | 25 L | $40 | Close interval |
| Parking | Same 500 km period | $36 | Exclude from fuel rate |

## A case that changes the answer

A partial final fill leaves the tank level unmatched. Carry that entry forward until the next confirmed full fill before reporting measured consumption.

## Verify the result

Sum distance and volume before computing the overall rate. Verify that a boundary fill is counted as fuel only for the interval it closes.
