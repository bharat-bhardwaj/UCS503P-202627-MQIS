# MQIS Project Journal — Asmita — Week 10

## Week 10: Integrating the AI Assistant into the Dashboard

### Context

The task for this week was to integrate the RAG assistant panel into the
Streamlit dashboard.

### Error / Confusion

The assistant needed to fit into the existing dashboard workflow without
making the inspection and analytics views harder to use. It was also
important that a question be answered using the latest available
production summary rather than stale values.

### Key Observation

The assistant is most useful when it is presented alongside the live
dashboard, because operators can compare its explanation with the
displayed statistics. The UI should keep the question input and
generated answer distinct from the inspection controls.

### Solution

Added the assistant interaction to the dashboard flow: the operator
enters a question, the application obtains the current production
summary, and the question-answering component generates a response for
display. Kept the assistant panel separate from the inspection and
analytics sections.

**Because** \> The assistant should complement the dashboard's
operational information, not interrupt or replace the core inspection
workflow.
