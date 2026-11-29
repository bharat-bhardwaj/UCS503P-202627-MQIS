# MQIS Project Journal — Rishit — Week 13

## Week 13: Validating Analytics Against Manual Ground Truth

### Context

The task for this week was to validate the analytics calculations
against manually computed values using the inspection records.

### Error / Confusion

A dashboard can display plausible-looking numbers even when a grouping
or rejection-rate calculation is incorrect. Testing only a few displayed
values would not establish that the underlying calculations are correct.

### Key Observation

The project proposal calls for at least 50 inspections across three
simulated production lines and comparison of system-reported rejection
rates and status flags against manually tallied ground truth.

### Solution

Prepared or used a fixed set of inspection records for validation,
manually tallied the totals and rejections by line, and compared the
expected rejection rates and status classifications with the analytics
output. Recorded any discrepancies for correction.

**Because** \> Comparing calculated results with an independently
prepared ground truth is a direct way to verify analytics correctness.
