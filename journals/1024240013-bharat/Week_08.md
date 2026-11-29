# MQIS Project Journal — Asmita — Week 8

## Week 8: Implementing End-to-End Shift-Report Generation

### Context

The task for this week was to implement `generate_report()` and connect
the production summary, retrieval component, and local LLM.

### Error / Confusion

The main design question was what information should be passed to the
LLM. Passing only the production summary would leave out
factory-specific explanations, while passing only retrieved chunks would
omit the current shift's actual performance.

### Key Observation

The report requires both sources: current analytics provide the
numerical picture, and retrieved knowledge provides relevant maintenance
or defect context. These inputs have different roles and should remain
clearly separated.

### Solution

Implemented the report-generation flow to accept a `ProductionSummary`,
prepare a query/context for retrieval, collect the relevant knowledge
chunks, and combine them with the summary in the prompt sent to the
local LLM through `LLMClient`. The generated response is returned as a
readable shift report.

**Because** \> The LLM should interpret and communicate the evidence; it
should not replace the analytics calculations or retrieval step.
