# Lab: Llama 3.2 (3B) + Kubernetes MCP Server

## Flow

```
you ──► chat.py ──► Ollama (llama3.2:3b)
           │            │
           │            └─ decides: "call list_pods"
           ▼
      MCP server (server.py :8082) ──► kind cluster (Kubernetes API)
           │
           └─ result ──► back to Llama ──► final answer
```

| Component | Role |
|---|---|
| Ollama + llama3.2:3b | The model (brain) |
| `server.py` | MCP server exposing Kubernetes tools |
| `chat.py` | Agent loop: connects Llama and MCP |
| kind | Local Kubernetes cluster |

---

## 1. Prerequisites

```bash
free -h            # 8 GB+ RAM recommended
docker --version
kubectl version --client
kind --version
python3 --version
```

---

## 2. Install Ollama and pull model

```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama --version
systemctl status ollama

ollama pull llama3.2:3b
ollama run llama3.2:3b "say hello"
```

---

## 3. Kubernetes test cluster

```bash
kind create cluster                      # skip if one exists
kubectl get nodes

kubectl create deploy web --image=nginx --replicas=2
kubectl create deploy broken --image=nginx:doesnotexist   # intentionally failing
kubectl get pods
```

---

## 4. Python environment

```bash
mkdir -p ~/my-mcp && cd ~/my-mcp
python3 -m venv venv && source venv/bin/activate
pip install fastmcp kubernetes ollama mcp
```

---

## 5. server.py

```python
import os
from fastmcp import FastMCP
from kubernetes import client, config
from kubernetes.client.exceptions import ApiException

config.load_kube_config()
core, apps = client.CoreV1Api(), client.AppsV1Api()
ALLOW_WRITE = os.getenv("ALLOW_WRITE") == "1"
MAX_CHARS = 6000

mcp = FastMCP("my-k8s")


def cap(text: str) -> str:
    return text if len(text) <= MAX_CHARS else "...(truncated)\n" + text[-MAX_CHARS:]


def api_error(e: ApiException) -> str:
    return f"Kubernetes API error {e.status}: {e.reason}"


@mcp.tool()
def list_pods(namespace: str = "default") -> list[dict] | str:
    """List pods with status and restart counts. Use namespace 'all' for every namespace."""
    try:
        pods = (core.list_pod_for_all_namespaces() if namespace == "all"
                else core.list_namespaced_pod(namespace)).items
    except ApiException as e:
        return api_error(e)
    out = []
    for p in pods:
        statuses = p.status.container_statuses or []
        waiting = next((c.state.waiting.reason for c in statuses if c.state.waiting), None)
        out.append({
            "name": p.metadata.name,
            "namespace": p.metadata.namespace,
            "phase": p.status.phase,
            "waiting_reason": waiting,
            "restarts": sum(c.restart_count for c in statuses),
        })
    return out


@mcp.tool()
def get_pod_logs(name: str, namespace: str = "default",
                 container: str | None = None, tail_lines: int = 50) -> str:
    """Get the last N log lines of a pod. Pass container if the pod has several."""
    try:
        return cap(core.read_namespaced_pod_log(
            name, namespace, container=container, tail_lines=min(tail_lines, 200)))
    except ApiException as e:
        return api_error(e)


@mcp.tool()
def get_pod_events(name: str, namespace: str = "default") -> list[str] | str:
    """Get events for a pod. Best tool for finding out why a pod is failing."""
    try:
        ev = core.list_namespaced_event(namespace, field_selector=f"involvedObject.name={name}")
    except ApiException as e:
        return api_error(e)
    return [f"{e.type} {e.reason}: {e.message}" for e in ev.items] or ["No events found"]


@mcp.tool()
def list_deployments(namespace: str = "default") -> list[dict] | str:
    """List deployments with desired and ready replicas."""
    try:
        items = apps.list_namespaced_deployment(namespace).items
    except ApiException as e:
        return api_error(e)
    return [{"name": d.metadata.name, "desired": d.spec.replicas,
             "ready": d.status.ready_replicas or 0} for d in items]


@mcp.tool()
def scale_deployment(name: str, replicas: int, namespace: str = "default") -> str:
    """Scale a deployment to the given number of replicas."""
    if not ALLOW_WRITE:
        return "Refused: server is read-only (start with ALLOW_WRITE=1 to enable)."
    if not 0 <= replicas <= 10:
        return "Refused: replicas must be between 0 and 10."
    try:
        apps.patch_namespaced_deployment_scale(name, namespace, {"spec": {"replicas": replicas}})
    except ApiException as e:
        return api_error(e)
    return f"{name} scaled to {replicas}"


if __name__ == "__main__":
    mcp.run(transport="http",
            host=os.getenv("MCP_HOST", "127.0.0.1"),
            port=int(os.getenv("MCP_PORT", "8082")))
```

---

## 6. chat.py

```python
import asyncio
import json
import os

import ollama
from mcp import ClientSession

# mcp 2.x renamed this function; support both
try:
    from mcp.client.streamable_http import streamable_http_client as http_client
except ImportError:
    from mcp.client.streamable_http import streamablehttp_client as http_client

MCP_URL = os.getenv("MCP_URL", "http://localhost:8082/mcp")
OLLAMA_URL = os.getenv("OLLAMA_URL", "http://localhost:11434")
MODEL = os.getenv("MODEL", "llama3.2:3b")
MAX_STEPS = 6
MAX_TOOL_CHARS = 6000

SYSTEM = (
    "You are a Kubernetes assistant. Use the provided tools to answer. "
    "Never guess cluster state; call a tool instead. "
    "When a pod is failing, check its events. Keep answers short."
)


def schema_of(tool):
    """mcp 1.x uses inputSchema, mcp 2.x uses input_schema."""
    return (
        getattr(tool, "input_schema", None)
        or getattr(tool, "inputSchema", None)
        or {"type": "object", "properties": {}}
    )


def text_of(result):
    parts = [c.text for c in result.content if hasattr(c, "text")]
    return "\n".join(parts) if parts else str(result)


async def main():
    async with http_client(MCP_URL) as streams:
        read, write = streams[0], streams[1]
        async with ClientSession(read, write) as mcp:
            await mcp.initialize()

            tools = (await mcp.list_tools()).tools
            print(f"Connected. Tools: {[t.name for t in tools]}\n")

            ollama_tools = [
                {
                    "type": "function",
                    "function": {
                        "name": t.name,
                        "description": t.description or "",
                        "parameters": schema_of(t),
                    },
                }
                for t in tools
            ]

            llm = ollama.AsyncClient(host=OLLAMA_URL)
            msgs = [{"role": "system", "content": SYSTEM}]

            while True:
                try:
                    q = input("you> ").strip()
                except (EOFError, KeyboardInterrupt):
                    print()
                    break
                if not q:
                    continue
                if q in ("exit", "quit"):
                    break

                msgs.append({"role": "user", "content": q})

                for _ in range(MAX_STEPS):
                    try:
                        resp = await llm.chat(
                            model=MODEL,
                            messages=msgs,
                            tools=ollama_tools,
                            options={"num_ctx": 8192},
                        )
                    except Exception as e:
                        print(f"\n(Ollama error: {e})\n")
                        break

                    msg = resp.message
                    msgs.append(msg)

                    if not msg.tool_calls:
                        print(f"\nllama> {msg.content}\n")
                        break

                    for call in msg.tool_calls:
                        name = call.function.name
                        args = dict(call.function.arguments)
                        print(f"  [tool] {name}({json.dumps(args)})")
                        try:
                            result = await mcp.call_tool(name, args)
                            text = text_of(result)
                        except Exception as e:
                            text = f"Tool error: {e}"
                        msgs.append({
                            "role": "tool",
                            "tool_name": name,
                            "content": text[:MAX_TOOL_CHARS],
                        })
                else:
                    print("\n(stopped: too many tool steps)\n")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 7. Run

Terminal 1, MCP server:

```bash
cd ~/my-mcp && source venv/bin/activate
python server.py
# remote access: MCP_HOST=0.0.0.0 python server.py
# enable writes: ALLOW_WRITE=1 python server.py
```

Terminal 2, chat client:

```bash
cd ~/my-mcp && source venv/bin/activate
python chat.py
```

---

## 8. Verify

Optional: test the MCP server without Llama.

```bash
npx @modelcontextprotocol/inspector --cli http://localhost:8082/mcp \
  --transport http --method tools/list
```

Test prompts in `chat.py`:

```
you> which pods are unhealthy and why?
you> how many replicas does web have?
you> scale web to 3
```

Expected:
- `[tool] list_pods(...)` then `[tool] get_pod_events(...)`
- Answer mentions the `broken` pod with `ImagePullBackOff`
- Scaling is refused until the server is started with `ALLOW_WRITE=1`

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| `ImportError: streamablehttp_client` | Already handled in `chat.py` (mcp 2.x rename) |
| `no attribute 'inputSchema'` | Already handled by `schema_of()` |
| `ExceptionGroup` traceback | Read the **last** error line, not the top |
| Connection refused | Is `server.py` running? `ss -tlnp \| grep 8082` |
| `400 Missing session ID` | Client skipped `initialize`; use a real MCP client |
| `400` after binding `0.0.0.0` | Connect to the VM IP, not `0.0.0.0`; may be Host-header check |
| Model ignores tools | 3B is weak at tool calling; try `MODEL=llama3.1:8b` |
| Slow replies | Normal on CPU; check `ollama ps` |
| `model not found` | `ollama list`, then set `MODEL=` |

---

## 10. Safety notes

- Writes are off by default (`ALLOW_WRITE`), and replicas are capped at 10.
- Do not expose port 8082 publicly; there is no authentication.
- For remote access use Tailscale, an SSH tunnel, or a token proxy with TLS.
