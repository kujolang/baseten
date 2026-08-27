# Baseten Provider for Kujo

[![Version](https://img.shields.io/badge/version-0.1.0-black)](https://github.com/kujolang/baseten/releases/tag/v0.1.0)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-black)](https://github.com/kujolang/kujo)

Baseten model deployment provider for Kujo with OpenAI-compatible inference,
deployment endpoint configuration, streaming-ready request semantics, and
provider-native metadata.

## Install

```bash
kujo kennel add github:kujolang/baseten@v0.1.0
kujo kennel install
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
print(result["data"])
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

Baseten chat uses the public OpenAI-compatible driver. Deployment endpoint
configuration and native response metadata remain provider-owned.

```kujo
from baseten import baseten_provider
from ai_sdk import generate_text

provider := baseten_provider({"model": "my-deployment"})
result := generate_text(provider, {"messages": [{"role": "user", "content": "Hello."}]})
print(result["text"])
```

## Authentication and security

Set `BASETEN_API_KEY`. Credentials are sent only to approved Baseten HTTPS
endpoints, with embedded-credential rejection and redacted errors.

## Testing and docs

```bash
bash scripts/release_quality_gate.sh
```

See [`docs/`](docs/) for implementation and conformance evidence.
