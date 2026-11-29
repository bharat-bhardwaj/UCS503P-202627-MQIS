# MQIS Project Journal — Rishit — Week 9

## Week 9: Implementing Production-Line Status Flags

### Context

The task for this week was to add line-status flags with the categories
Normal, Warning, and Critical.

### Error / Confusion

The status of a production line should be based on its rejection
behaviour, but the classification depends on threshold values. Without
clearly defined thresholds, the same rejection rate could be interpreted
differently in different parts of the application.

### Key Observation

Status classification should be centralized in the analytics layer. This
prevents the dashboard from independently interpreting rejection rates
and potentially displaying inconsistent statuses.

### Solution

Added the line-status calculation to the analytics workflow using the
agreed rejection-rate thresholds for Normal, Warning, and Critical. Kept
the status result alongside the line-wise metrics so the dashboard could
display it directly.

**Because** \> A single source of truth for status classification keeps
the analytics output and dashboard indicators consistent.
