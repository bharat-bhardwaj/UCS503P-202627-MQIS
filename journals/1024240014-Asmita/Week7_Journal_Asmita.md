# MQIS Project Journal — Asmita — Week 7

## Week 7: Designing the Shift-Report Prompt Template

### Context

The task for this week was to draft the prompt template for generating
shift reports using the retrieved factory knowledge and the current
production summary.

### Error / Confusion

A basic prompt could produce a readable report, but it was not clear how
to prevent the model from mixing actual production statistics with
general explanations retrieved from the knowledge base. There was also a
risk of the model inventing causes when the retrieved context did not
contain enough evidence.

### Key Observation

The report needs to distinguish between measured information, such as
rejection counts and line-wise rejection rates, and supporting
explanations retrieved from factory notes. The prompt should also make
missing information explicit instead of encouraging unsupported
conclusions.

### Solution

Structured the prompt into separate sections for the production summary,
retrieved context, and reporting instructions. The instructions ask the
model to summarize the observed situation, mention relevant recurring
defects, connect possible causes only when supported by the retrieved
notes, and state when the available information is insufficient.

**Because** \> A grounded report should explain the available evidence
without turning a possible cause into a confirmed root cause.
