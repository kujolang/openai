# Kujo OpenAI Provider

[![Version](https://img.shields.io/badge/version-0.1.2-black)](https://github.com/kujolang/openai/releases/tag/v0.1.2)
[![License](https://img.shields.io/badge/license-MIT-lightgrey)](LICENSE)
[![built with Kujo](https://img.shields.io/badge/built%20with-Kujo-white.svg)](https://github.com/kujolang/kujo)

Native OpenAI Responses API support for Kujo, with normalized AI SDK integration.

## Install

The current source requires Kujo 1.6.0 or later. The commands below install the published v0.1.2 release.

```bash
kujo run /path/to/kennel/kennel.kujo \
  -- add github:kujolang/openai@v0.1.2 \
  --alias openai
kujo run /path/to/kennel/kennel.kujo -- install
export OPENAI_API_KEY=your-key
```

## 30-second quick start

```kujo
from openai import create_client, client_responses

client := create_client({})
request := {
    "model": "gpt-5.5",
    "input": "Hello from Kujo!"
}

result := client_responses(client, request)

print(result["data"]["output"][0]["content"][0]["text"])
```

## Native API

The native client preserves Responses output items, built-in tools, reasoning, structured output, request IDs, streaming, embeddings, and usage. Use it for OpenAI-specific features.

## AI SDK integration

`openai_provider({"model": "gpt-5.5"})` exposes normalized chat, streaming, tool calls, structured output, and numeric embeddings through the Responses package. Native output items, including reasoning metadata, remain available in the result. [OpenAI Responses API](https://developers.openai.com/api/reference/typescript/resources/responses)

## Authentication and security

Set `OPENAI_API_KEY` for `https://api.openai.com`. Supply a gateway’s own key explicitly when configuring a different HTTPS origin. Both clients disable redirects. The native client caps response bodies at 8 MiB and redacts the configured credential from returned data, errors, and stream receipts.

## Testing and documentation

```bash
bash scripts/release_quality_gate.sh
bash scripts/verify_installed_package.sh
```

The default gate is deterministic and offline. See [docs/](docs/) for implementation and Contract v1 evidence.
