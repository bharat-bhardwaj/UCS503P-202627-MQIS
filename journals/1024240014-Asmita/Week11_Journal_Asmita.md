# MQIS Project Journal — Asmita — Week 11

## Week 11: Completing the RAG Panel Milestone

### Context

This week corresponded to Milestone 2, where the RAG panel was expected
to work as part of the application.

### Error / Confusion

The individual pieces---retrieval, prompt construction, LLM generation,
and dashboard display---could work independently but still fail when
connected. Input formats and missing or empty retrieval results needed
to be handled consistently.

### Key Observation

Integration reliability depends on clear interfaces between the
components. In particular, the report and question-answering functions
need predictable inputs, and the UI needs a safe response when retrieval
returns little or no useful context.

### Solution

Reviewed the end-to-end RAG flow from the dashboard to retrieval and
generation. Checked that the production summary and retrieved chunks
were passed in the expected format, and added or refined handling for
empty context and unsuccessful generation where required.

**Because** \> A working milestone is not just a successful model call;
it is a complete user-facing flow that behaves sensibly when inputs are
incomplete.
