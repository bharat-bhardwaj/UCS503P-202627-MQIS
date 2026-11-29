# Week 15 : AI Report Falling Back After Switching to Groq

*Date: 28 Nov 2026*

## Error
The shift report showed the fallback text instead of a generated report:
```
The AI model is not reachable right now, so here is the raw data instead.
```
The terminal log showed the real cause:
```
404 Client Error: Not Found for url:
https://api.groq.com/openai/v1/chat/completions
```

## Relevant Context
I had just switched `rag.py` from local Ollama to the Groq API so the app
can be deployed without a local model. The default model name in
`ask_llm()` was `llama-3.3-70b-versatile`, and the app was run with
`LLM_PROVIDER=groq` and my `GROQ_API_KEY` set in the terminal.

## Key Observation
The fallback message hid the cause on screen, so I had to read the
terminal. The 404 meant the model name I had configured no longer exists
on Groq; the model had been retired. Hardcoding a model name for a hosted
service is fragile because providers retire models over time.

## Solution
Changes made in `rag.py`:
1. **Checked what was actually available.** Queried Groq's `/v1/models`
   endpoint with my key to list the active models, then changed the default
   `LLM_MODEL` in `ask_llm()` to `openai/gpt-oss-20b`.
2. **Cleaned the settings.** `_setting()` now calls `.strip()` on values
   read from environment variables or Streamlit secrets, so stray spaces
   cannot corrupt the authorization header.
3. **Better error logging.** `ask_llm()` now prints `resp.status_code` and
   `resp.text` before calling `resp.raise_for_status()`, so API errors can
   be diagnosed from the terminal.

Re-ran with `LLM_PROVIDER=groq`, `GROQ_API_KEY` and
`LLM_MODEL="openai/gpt-oss-20b"` set. The app connected to Groq without
Ollama running and produced complete, structured shift reports with causes
and corrective actions.

**Because:** a graceful fallback keeps the app from crashing, but it can
hide the reason for a failure unless the error is also logged. Keeping the
model name configurable (`LLM_MODEL`) means a retired model can be swapped
by changing a setting, not by editing code.
