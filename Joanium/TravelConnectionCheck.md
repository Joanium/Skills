---
name: Travel Connection Check
description: Assess itinerary transfers using local dates, terminal changes and required buffers.
---

# Travel Connection Check

## Before you start

Get exact dates, local arrival and departure times, terminal identifiers, baggage arrangements and the deadline for reaching the gate or platform. Check whether the itinerary crosses midnight.

## Workflow

1. Normalize timestamps with dates and time zones. Verify station or airport identities, ticket links and overnight changes.
2. Subtract deplaning, baggage, transfers, screening and boarding cutoffs from the available interval. Use ranges for uncertain stages.
3. Calculate elapsed time from dated timestamps, then subtract sequential tasks. For an unknown queue, show the maximum queue the itinerary can absorb. Keep published minimums distinct from personal comfort margins.
4. Show remaining slack, assumptions and a backup option to verify. Avoid promising a connection or rebooking.

## Worked example

**Request**

> My train arrives at 23:40. The next train leaves at 00:25 the following day. The platform walk takes 18 minutes and boarding closes five minutes early.

**Suggested response**

There are 45 minutes between trains. Reach the platform by 00:20. After the 18-minute walk, 22 minutes remain for arrival delays and navigation. Verify the station is open for the overnight transfer.

## Final check

Check local dates on the backup option and identify the next decision point if the incoming service runs late.

## Another case

A 90-minute gap with 55 minutes of transfer tasks and a 20-minute boarding cutoff leaves 15 minutes of slack.
