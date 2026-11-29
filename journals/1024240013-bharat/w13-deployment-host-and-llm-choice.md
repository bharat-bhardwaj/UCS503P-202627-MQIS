# Week 13 : Choosing Where to Deploy an App That Depends on Local Ollama

*Date: 28 Nov 2026*

## Problem
Our instructor asked us to deploy the project instead of only running it
locally. MQIS is a Streamlit dashboard whose AI report feature calls a
Llama 3.2 model through Ollama on my own laptop. I needed a free, easy host
and a way to keep the AI reports working once the app is online.

## Relevant Context
- Streamlit runs as a long-lived Python server that keeps a connection open
  for each visitor.
- `rag.py` called `ollama.chat(model="llama3.2")`, which needs the Ollama
  app and the downloaded model on the same machine as the app.
- Options considered: Vercel, Streamlit Community Cloud, Hugging Face
  Spaces, and container hosts such as Render, Fly.io and Google Cloud Run.

## Key Observation
- Vercel is built for static frontends and short-lived serverless
  functions, so it does not suit a long-running Streamlit process.
- Streamlit Community Cloud deploys straight from a GitHub repository for
  free. Its documentation lists resource limits (about 2 CPU cores and
  2.7 GB of memory in the figures I read, which can change) and puts idle
  apps to sleep after roughly 12 hours.
- Hugging Face's current documentation says creating Docker or Gradio
  Spaces needs a paid plan, even though older tutorials still call it
  free, so I did not rely on it.
- Ollama needs a background server and a multi-gigabyte model, which cannot
  run on Streamlit Community Cloud. A hosted LLM API is the realistic
  replacement, and Groq offers a free tier.

## Solution
- **Host:** Streamlit Community Cloud, deploying from a GitHub repository.
- **LLM:** added a provider switch in `rag.py`. With nothing set it keeps
  using Ollama locally; with `LLM_PROVIDER=groq` it calls the Groq API.
  The API key lives in an environment variable locally and in Streamlit's
  Secrets settings online, and is never committed to GitHub.
- **Fallback:** if the model cannot be reached, the report area shows the
  raw statistics and the retrieved factory notes instead of crashing.

**Because:** a deployment target has to match how the app runs. A
long-running server needs a host that allows one, and a model that only
exists on my laptop has to be replaced by a service the hosted app can
reach over the internet.
