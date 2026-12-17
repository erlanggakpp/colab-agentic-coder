# Colab Agentic Coder

Run open-source coding LLMs on a free Google Colab **T4 GPU (15 GB VRAM)** and serve them to **OpenCode** (or any OpenAI-compatible client) through an **ngrok** tunnel.

These notebooks turn Colab into a remote OpenAI-compatible API backend with streaming, tool/function calling, and model discovery — no local GPU required.

## 📚 Notebooks

| Notebook | Model | Runtime | Served context |
| --- | --- | --- | --- |
| [`colab_mimo_v26.ipynb`](colab_mimo_v26.ipynb) | Mimo v2.6 9B (`mimo-v2.6:9b` → alias `mimo-coder`) | Ollama | 65,536 tokens |
| [`colab_qwen35_opencode.ipynb`](colab_qwen35_opencode.ipynb) | Qwen3.5 9B (`qwen3.5:9b` → alias `qwen35-coder`) | Ollama | 65,536 tokens |
| [`colab_opencode_backend.ipynb`](colab_opencode_backend.ipynb) | Qwen2.5-Coder 7B Instruct (4-bit NF4) | Transformers + FastAPI | 32,768 tokens |

- **Ollama notebooks** (`colab_mimo_v26`, `colab_qwen35_opencode`) let Ollama handle the chat template, streaming, and native tool calling. They serve:
  - `POST /v1/chat/completions`
  - `GET /v1/models`
  - `GET /api/version` (Ollama health/version)
- **`colab_mimo_v26.ipynb`** also verifies GPU offload (`/api/ps`), validates the ngrok token before downloading the model, and logs its warmup request/response as JSON Lines to `/tmp/mimo_request_log.jsonl`. Note: this logs requests made by the notebook itself, not OpenCode traffic passing through ngrok.
- **`colab_opencode_backend.ipynb`** serves its own FastAPI backend with:
  - `POST /v1/chat/completions` (streaming and non-streaming)
  - `GET /v1/models`
  - `GET /health`

## ✅ Requirements

- Google account with Colab access and a **T4 GPU** runtime (`Runtime` → `Change runtime type` → `T4 GPU`)
- [ngrok](https://ngrok.com) account and auth token — get one at [dashboard.ngrok.com/get-started/your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken)
- Optional: [OpenCode](https://opencode.ai) or any OpenAI-compatible client

## 🚀 Quickstart

1. Open a notebook in Google Colab (upload it or open it from GitHub).
2. Set the runtime to **T4 GPU**.
3. Add your ngrok token as a Colab Secret named **`NGROK_AUTHTOKEN`** (enable **Notebook access**), or set it directly in the config variable in Cell 2.
4. Run the cells top to bottom. The first run downloads the model (~7–8 GB for the 9B Ollama models); later runs reuse the Colab cache.
5. Copy the printed **OpenAI Base URL** (e.g. `https://YOUR-NGROK-URL.ngrok-free.dev/v1`).
6. Point OpenCode (or another OpenAI-compatible client) at that URL.

## ⚙️ OpenCode Setup

Add the provider to your global OpenCode config:

- Linux / macOS / WSL: `~/.config/opencode/opencode.json`
- Windows (including the OpenCode desktop app): `%USERPROFILE%\.config\opencode\opencode.json`

Example for the Mimo notebook (replace the `baseURL` with the URL printed by Colab):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "colab-mimo": {
      "name": "Google Colab (Mimo v2.6 9B)",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://YOUR-NGROK-URL.ngrok-free.dev/v1",
        "apiKey": "ollama"
      },
      "models": {
        "mimo-coder": {
          "name": "Mimo v2.6 9B (Colab T4)",
          "family": "Colab Mimo",
          "limit": {
            "context": 65536,
            "output": 16384
          }
        }
      }
    }
  }
}
```

Then pick `colab-mimo/mimo-coder` in the model picker, or run:

```bash
opencode run -m colab-mimo/mimo-coder "Explain this repository"
```

OpenCode reloads config changes live; if the provider/model does not appear right away, use `/reload`. For the other notebooks, change the provider key, `baseURL`, and model ID to match the config printed by that notebook (`qwen35-coder` for Qwen3.5, `qwen2.5-coder-7b` for the FastAPI backend).

## ⚠️ Notes & Limitations

- **Context window:** 65,536 tokens (Ollama notebooks) is the **total** budget shared by the system prompt, tool definitions, conversation, tool output, and the reply. It works for small/medium tasks, but long agentic sessions will trigger OpenCode's auto-compaction. Start a fresh session per task and avoid pasting huge files or logs.
- **Speed:** T4 inference is slower than a local/paid GPU, especially with long prompts and contexts. Ollama models are loaded fully on the GPU (~7 GB VRAM for the 9B Q4 models).
- **ngrok URL changes:** With the free tier, the public URL changes whenever the tunnel or Colab runtime restarts. Update `baseURL` in your OpenCode config if the URL changes.
- **Keep Colab alive:** Leave the Colab tab open; stopping the cell or runtime shuts down Ollama and the tunnel.
- **Public endpoint:** The ngrok URL is effectively an unauthenticated public API — don't share it.
- **Colab limits:** Free Colab runtimes can disconnect or time out; this setup is best suited for on-demand sessions rather than an always-on server.
