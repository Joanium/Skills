---
name: Group Availability Finder
description: Find overlapping availability across dates and time zones while respecting required attendees.
---

# Group Availability Finder

## Before you start

Collect the date range, exact availability, participant time zones, required overlaps and any breaks between calls. Identify dates where a person's local working day differs from the organizer's.

## Workflow

1. Collect dated windows, time zones, meeting length and required participants. Resolve ambiguous abbreviations and daylight saving changes.
2. Intersect required windows in one time standard, then rank by optional attendance and inconvenience. Preserve day changes.
3. Split overnight windows at the date boundary before comparing. For recurring calls, validate the next clock change and consider rotating inconvenience across weeks.
4. Return candidate times in each participant's local date and time. If none fit, identify the smallest adjustment to request.

## Worked example

**Request**

> On June 10, Ana is available 14:00–16:00 UTC and Bo is available 16:30–18:00 at UTC+2. We need 45 minutes.

**Suggested response**

Bo's window converts to 14:30–16:00 UTC. The earliest slot is 14:30–15:15 UTC, which is 16:30–17:15 for Bo. The latest possible start is 15:15 UTC. Both options stay within the supplied windows.

## Final check

Convert the selected interval back to each original time zone and verify both endpoints. Mark invitations as proposed unless actually sent.

## Another case

With windows of 9 to 11 and 10 to noon in one zone, a 90-minute call needs a 30-minute extension.
