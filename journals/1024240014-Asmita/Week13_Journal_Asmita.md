# MQIS Project Journal — Asmita — Week 13

## Week 13: Evaluating Report Quality and Latency

### Context

The task for this week was to evaluate the quality and latency of
generated reports against the project targets.

### Error / Confusion

A report can sound fluent while still being inaccurate, too generic, or
weakly connected to the retrieved context. Measuring generation time
alone would therefore not be enough to assess the reporting assistant.

### Key Observation

The proposal identifies report-generation latency, with a target of
under 30 seconds on local hardware, and qualitative feedback on report
usefulness. Grounding and relevance also need to be checked when
reviewing generated output.

### Solution

Prepared representative questions and production-summary cases for
testing. Reviewed whether generated reports reflected the supplied
statistics, used retrieved factory notes appropriately, avoided
unsupported root-cause claims, and completed within the proposed latency
target. Recorded issues for correction.

**Because** \> Report quality must be judged by both usefulness and
faithfulness to the available evidence, not by fluency alone.
