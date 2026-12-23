# Baseten Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.2.0-black)](https://github.com/kujolang/baseten/releases/tag/v0.2.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Baseten model deployment provider for Kujo with OpenAI-compatible inference,
explicit deployment endpoints, native JSON responses, and AI SDK streaming.
The native HTTPS redirect policy requires Kujo 1.2.0 or newer.

## Install

Verified offline with Kujo 1.11.0 and Kennel 1.2.1. The package pins AI SDK commit f3126dded28102f40d0ddecd50a559105c66f905. This commit is newer than AI SDK v1.2.0. The offline gate also passed with AI SDK v1.2.0.

The current package requires Kujo 1.6.0 or newer.

```bash
kennel add github:kujolang/baseten@v0.2.0
kennel install
```

## 30-second quick start

```kujo
from baseten import create_client, chat

client := create_client({
    "api_key": env("BASETEN_API_KEY"),
    "model": "my-deployment",
})

result := chat(client, {
    "messages": [{"role": "user", "content": "Say hello."}],
})
if result["ok"] {
    print(result["data"])
} else {
    eprint("Baseten request failed.")
    exit(1)
}
```

## Native Provider API

Baseten's deployment is the native configuration boundary. Keep the deployment
or model endpoint and hosted/self-managed base URL explicit.

```kujo
from baseten import create_client, chat

client := create_client({
    "base_url": "https://inference.baseten.co/v1",
    "api_key": env("BASETEN_API_KEY"),
    "model": "my-deployment",
})

result := chat(client, {
    "messages": [
        {"role": "user", "content": "Explain deployment inference."},
    ],
    "temperature": 0.2,
})
```

## AI SDK integration

The Baseten driver uses the AI SDK's OpenAI-compatible response normalization.
It forwards the resolved chat options and supports tool calls and streaming.
For streamed responses, call `chat_completion_stream`.

```kujo
from baseten import baseten_provider
from src.ai_sdk import create_client, create_message, chat_completion

client := create_client(baseten_provider({"model": "my-deployment"}), env("BASETEN_API_KEY"))
result := chat_completion(client, [create_message("user", "Hello.")], {})
if result["ok"] { print(result["output_text"]) }
```

## Authentication and security

Set `BASETEN_API_KEY`. Native requests use the configured HTTPS base URL and keep redirects disabled. Configure `base_url` explicitly for a deployment or proxy you trust. Native error details redact the API key.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

Install the pinned Kennel dependency first, or set `AI_SDK_ROOT` to an existing AI SDK checkout. See [`docs/`](docs/) for implementation and conformance evidence.
