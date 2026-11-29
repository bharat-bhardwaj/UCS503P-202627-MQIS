# MQIS Project Journal — Asmita — Week 9

## Week 9: Implementing Question Answering for Free-Text Queries

### Context

The task for this week was to implement `answer_question()` so an
operator can ask questions about production quality in natural language.

### Error / Confusion

A question such as "Why is Line 1 rejecting more today?" needs current
line-level statistics as well as relevant factory knowledge. A
retrieval-only answer could discuss a defect cause without checking
whether that defect is actually prominent in the current data.

### Key Observation

Question answering needs to use the production summary as the source of
current operational facts and retrieval as supporting context. The
response should not claim a cause merely because a retrieved note
mentions it.

### Solution

Designed the question-answering flow to take the user's question and the
current `ProductionSummary`, retrieve relevant knowledge using the
question, and pass both the summary and retrieved context to the LLM.
The prompt instructs the model to answer from the supplied information
and identify any evidence gaps.

**Because** \> Combining live analytics with retrieved factory knowledge
makes the answer more useful while reducing unsupported explanations.
