Here is a clean, self-contained Markdown guide summarizing why `agy` (Google Antigravity CLI) cannot be routed to a local Llama model, followed by minimal setup steps for **OpenCode** connected directly to your local Ollama server (`11434`).

```markdown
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

```

*(Optional)* Stop any unused LiteLLM background process:

```bash
pkill -f litellm || true

```

---

## 3. Install OpenCode

Run the official installer and reload your shell path:

```bash
curl -fsSL [https://opencode.ai/install](https://opencode.ai/install) | bash
export PATH="$HOME/.opencode/bin:$PATH"
opencode --version

```

---

## 4. Configure OpenCode for Local Ollama (`11434`)

Create `opencode.json` inside your project directory (`/home/john2/agy-demo`):

```bash
mkdir -p /home/john2/agy-demo
cat << 'EOF' > /home/john2/agy-demo/opencode.json
{
  "$schema": "[https://opencode.ai/config.json](https://opencode.ai/config.json)",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": {
        "baseURL": "[http://127.0.0.1:11434/v1](http://127.0.0.1:11434/v1)"
      },
      "models": {
        "llama3.2:latest": {
          "name": "Llama 3.2"
        }
      }
    }
  }
}
EOF

```

---

## 5. Launch and Select the Local Model

Start OpenCode in your project workspace:

```bash
cd /home/john2/agy-demo
opencode

```

Inside the OpenCode TUI:

1. Type `/models` and press **Enter**.
2. Select **Ollama (local) / Llama 3.2**.
3. Run a test prompt to verify local file inspection and code generation.

```

```
