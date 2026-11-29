# MQIS Project Journal — Rishit — Week 14

## Week 14: Bug Fixing and Dashboard Stabilization

### Context

This week was reserved for fixing unresolved issues and stabilizing the
dashboard before the final demonstration.

### Error / Confusion

Issues may arise from empty database results, missing defect labels,
timestamp handling, or dashboard refresh behaviour. A correction to one
calculation could also affect charts or status indicators that depend on
it.

### Key Observation

The dashboard should remain usable even when some categories have no
records. Data access, metric calculation, and visualization should be
checked separately when tracing a display issue.

### Solution

Reviewed the issues identified during integration and validation,
corrected the relevant database or analytics logic, and rechecked the
affected dashboard components. Re-ran the available validation cases to
confirm that the displayed values remained consistent after the fixes.

**Because** \> Stabilization requires checking both the underlying
calculations and every dashboard component that consumes them.
