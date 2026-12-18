---
name: Garden Bed Plant Spacing
description: Translate seed packet spacing into a row map and seedling count for a measured garden bed.
---

# Garden Bed Plant Spacing

## Step by step

1. Collect usable bed dimensions, reachable sides, mature plant spacing, row spacing and required edge margins. Use final spacing after thinning when planning permanent positions.

2. Deduct paths and permanent obstacles. Split an irregular bed into nonoverlapping rectangles and mark which edges border a shared planting area.

3. For a straight row subtract both end margins from its length. When the result is nonnegative, divide by plant spacing, round down and add one for the first center.

4. Repeat across the bed using row spacing. Compare the rotated layout only when access, light and the packet directions permit it.

5. List center coordinates from one marked corner. For mixed crops, leave the agreed separation between neighboring blocks rather than assuming identical spacing.

6. Return a row map, transplant count and separate seed-start estimate if a germination assumption is supplied. Preserve spare seedlings as a separate quantity.

## Worked example

> A bed is 200 by 100 cm. Plants need 40 cm along a row and rows need 50 cm. Leave 20 cm at the ends and 25 cm at the sides.

The first row centers are 20, 60, 100, 140 and 180 cm along the long side. Across the bed, rows sit at 25 and 75 cm.

That gives five plants per row and ten plants in total. Place a marker at each coordinate before planting to check reach from both sides.

| Row | Distance from near edge | Centers along length in cm | End margins |
| --- | --- | --- | --- |
| First | 25 cm | 20, 60, 100, 140, 180 | 20 cm each |
| Second | 75 cm | 20, 60, 100, 140, 180 | 20 cm each |

## A case that changes the answer

If a path divides a row, apply end margins on each segment. Total usable length alone can overstate the count.

## Verify the result

Check neighboring center distances and both outermost margins manually. Confirm a person can reach every position without stepping on a planting area.
