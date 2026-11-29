# Week 14 : Making the Code Safe to Run on a Server

*Date: 28 Nov 2026*

## Problem
Before deploying, I reviewed the app against what a hosted environment
expects. Nothing had crashed yet, but several things that worked on my
laptop were wrong or risky on a server.

## Relevant Context
Findings from the review:
1. **Relative paths.** `data/metal_nut/...`, `knowledge` and `defects.db`
   were all resolved from whatever folder the app was started in, so they
   break if the app is launched from a different directory.
2. **`importlib.reload`.** `app.py` reloaded `detector`, `analytics` and
   `rag` on every rerun. Reloading `rag.py` re-created the embedding model
   each time, which is wasteful and costly on a memory-limited host.
3. **Heavy dependency.** `sentence-transformers` pulls in PyTorch, which is
   several gigabytes.
4. **OpenCV package.** `opencv-python` expects desktop graphics libraries
   that servers usually do not have.
5. **Repository contents.** Nothing stopped the 1.8 GB virtual environment,
   `__pycache__` and `defects.db` from being committed.
6. **LLM failures.** If the model was unreachable, the report section had
   no graceful behavior.

## Key Observation
Each item was invisible during local development because my laptop already
had the right folder, plenty of memory, a desktop graphics stack and
Ollama running. They only matter once the app runs somewhere else.

## Solution
- Built all paths from `os.path.dirname(os.path.abspath(__file__))` in
  `app.py`, `database.py`, `detector.py` and `rag.py`.
- Removed the three `importlib.reload(...)` calls from `app.py`, and moved
  `st.set_page_config` to the top of the script.
- Replaced `sentence-transformers` with ChromaDB's built-in embedding
  function, which runs the same all-MiniLM-L6-v2 model through ONNX, so
  PyTorch is no longer needed. Chunks are now added in one batch and
  retrieved with `query_texts`.
- Wrote a `requirements.txt` that uses `opencv-python-headless`.
- Added a `.gitignore` for the virtual environment, `__pycache__`,
  `defects.db` and the Streamlit secrets file.
- Added the LLM fallback described in the host/LLM entry, and guarded
  `random.sample` with `min()` so a smaller image subset cannot crash it.
- Ran the app locally after the changes; it behaved exactly as before.

**Known limitation accepted for the demo:** every visitor to the deployed
app shares one SQLite file, and it resets when the app restarts. A
per-session database would fix this in a later version.

**Because:** deployment readiness is mostly about removing assumptions
about the machine. Paths, memory use, system libraries and external
services should all be explicit, not accidents of my laptop setup.
