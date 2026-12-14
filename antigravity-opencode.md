# Local Agentic Coding Setup: Moving from Antigravity (`agy`) to OpenCode + Ollama

## 1. Why Antigravity (`agy`) Cannot Map to Local Llama
* **Hardcoded Cloud Endpoints:** `agy` routes directly to Google's Antigravity cloud backend using saved OAuth credentials (`~/.config/antigravity/credential-user-scope`) and ignores `GOOGLE_GEMINI_BASE_URL` or local proxies (such as LiteLLM).
* **Quota Enforcement:** All `agy` requests hit Google servers and consume individual cloud quota (`429 RESOURCE_EXHAUSTED` when exhausted).
* **Solution:** Use **OpenCode**, an open-source terminal coding agent that natively connects to Ollama's OpenAI-compatible endpoint (`http://127.0.0.1:11434/v1`) with zero proxies and no cloud quotas.

---

## 2. Prerequisites (Verify Local Ollama)
Confirm Ollama is running on default port `11434` and serving your Llama model:

```bash
curl -s [http://127.0.0.1:11434/v1/chat/completions](http://127.0.0.1:11434/v1/chat/completions) \
  -H "Content-Type: application/json" \
  -d '{"model": "llama3.2:latest", "messages": [{"role": "user", "content": "Reply with OK"}]}'
