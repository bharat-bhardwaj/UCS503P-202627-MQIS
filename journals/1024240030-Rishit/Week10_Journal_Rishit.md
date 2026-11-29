# MQIS Project Journal — Rishit — Week 10

## Week 10: Developing the Live Statistics Panel

### Context

The task for this week was to add the live statistics panel to the
Streamlit dashboard, including key metrics and a bar chart.

### Error / Confusion

The dashboard needs to present enough information to help an operator
understand production quality without overcrowding the interface. It was
also important that the displayed metrics reflect the latest database
records.

### Key Observation

Summary metrics provide a quick overview, while charts make comparisons
between production lines or defect categories easier to interpret. Both
should use the same analytics output.

### Solution

Connected the analytics results to the Streamlit dashboard and organized
the statistics into summary values and visual breakdowns. Added a
bar-chart view for comparing the relevant line-wise or defect-wise
values, using the analytics output as its data source.

**Because** \> A dashboard is more useful when numerical summaries and
visual comparisons are derived from the same validated calculations.
