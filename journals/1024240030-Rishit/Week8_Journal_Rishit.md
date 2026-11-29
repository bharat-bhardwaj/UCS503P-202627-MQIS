# MQIS Project Journal — Rishit — Week 8

## Week 8: Adding Defect-Type and Hourly Breakdowns

### Context

The task for this week was to extend the analytics module with
defect-type and by-hour breakdowns.

### Error / Confusion

A simple overall rejection count does not reveal which defects occur
most often or when rejection activity increases. Timestamp values also
need to be interpreted consistently when grouping events by hour.

### Key Observation

Defect-type and hourly summaries provide different views of the same
inspection history. The defect breakdown helps identify recurring
categories, while the hourly breakdown helps identify periods with
higher failure activity.

### Solution

Extended the analytics calculations to group rejected inspection records
by defect type and inspection hour. Kept the grouping logic separate
from the database access so the results could be checked independently.

**Because** \> Breaking down the inspection log by category and time
makes recurring quality patterns easier to identify than an overall
rejection count alone.
