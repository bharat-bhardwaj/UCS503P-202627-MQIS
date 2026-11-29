# MQIS Project Journal — Rishit — Week 7

## Week 7: Building the Initial Analytics Module

### Context

The task for this week was to build `analytics.py`, starting with
rejection-rate calculations and line-wise summaries from the inspection
log.

### Error / Confusion

The rejection rate depends on the total number of inspections and the
number of rejected inspections for each line. It was important to define
how the calculation should behave when a line has no inspection records.

### Key Observation

Analytics should be calculated from the stored inspection events rather
than maintained as manually updated counters. This keeps the dashboard
consistent with the database log and makes the calculations
reproducible.

### Solution

Started the analytics module around the inspection records, grouping
events by production line and calculating total inspections, rejections,
and rejection rates. Considered the zero-inspection case so that a
missing denominator would not cause a division error.

**Because** \> Deriving metrics from the event log keeps the analytics
layer consistent with the recorded inspection history.
