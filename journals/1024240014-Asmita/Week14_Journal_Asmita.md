# MQIS Project Journal — Asmita — Week 14

## Week 14: Bug Fixing and Reliability Improvements

### Context

This week was reserved for fixing unresolved issues before the final
demonstration.

### Error / Confusion

Issues found during integration or evaluation can appear only for
particular questions, empty retrieval results, or incomplete production
data. Fixing one example without checking related cases could leave the
same problem elsewhere.

### Key Observation

The RAG pipeline has several connected stages, so an error in retrieval,
prompt construction, or generation can affect the final answer. Testing
each stage separately helps identify where a failure originates.

### Solution

Reviewed the issues recorded during testing, traced failures to the
relevant stage, and corrected the prompt or integration logic where
needed. Re-ran representative report-generation and question-answering
cases after changes to check that fixes did not break the normal flow.

**Because** \> Targeted regression checks are necessary to make sure a
local fix improves the complete reporting workflow.
