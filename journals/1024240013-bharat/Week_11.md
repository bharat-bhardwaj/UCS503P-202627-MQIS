# MQIS Project Journal — Rishit — Week 11

## Week 11: Completing the Full Analytics Panel

### Context

This week corresponded to Milestone 2, where the full analytics panel
was expected to be working.

### Error / Confusion

The analytics panel combines several metrics, breakdowns, and status
indicators. If these are calculated through separate, inconsistent
paths, the displayed totals may not agree.

### Key Observation

The panel should be treated as a presentation of a single analytics
result rather than a collection of unrelated calculations. This also
makes it easier to test the calculations independently from the UI.

### Solution

Reviewed the connection between the inspection log, analytics functions,
and Streamlit components. Checked that the dashboard displayed the
line-wise rejection rates, defect-type and hourly breakdowns, and
line-status flags using the analytics module's results.

**Because** \> Centralized calculations make the full dashboard easier
to validate and maintain.
