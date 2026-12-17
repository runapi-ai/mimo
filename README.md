<p align="center">
  <a href="https://github.com/runapi-ai/mimo">
    <h3 align="center">MiMo API Skill for RunAPI</h3>
  </a>
</p>

<p align="center">
  Configure OpenAI-compatible or Anthropic-compatible clients to use MiMo models on RunAPI.
</p>

<p align="center">
  <a href="https://runapi.ai/models/mimo"><strong>Model Reference</strong></a> | <a href="https://github.com/runapi-ai/mimo"><strong>Skill Repo</strong></a> | <a href="https://runapi.ai/models"><strong>All Models</strong></a>
</p>

<div align="center">

[![skills.sh](https://www.skills.sh/b/runapi-ai/mimo)](https://www.skills.sh/runapi-ai/mimo/mimo)
[![ClawHub](https://img.shields.io/badge/ClawHub-runapi--mimo-111827)](https://clawhub.ai/runapi-ai/runapi-mimo)
[![License](https://img.shields.io/github/license/runapi-ai/mimo)](https://github.com/runapi-ai/mimo/blob/main/LICENSE)

</div>
<br/>

Call `mimo-v2.6-pro` or `mimo-v2.6-flash` through RunAPI with text-only OpenAI
Chat Completions, synchronously or with SSE. MiMo 2.5 retains Chat Completions,
Responses, and Messages support. Point OpenAI-compatible clients at
`https://runapi.ai/v1` and keep billing on one RunAPI balance. This skill teaches Claude
Code, Codex, Gemini CLI, Cursor, and 50+ agents how to configure MiMo clients.

The canonical agent file is `skills/mimo/SKILL.md`.

## Install the skill

```bash
npx skills add runapi-ai/mimo -g
```

Or paste this prompt to your AI agent:

```text
Install the mimo skill for me:

1. Clone https://github.com/runapi-ai/mimo
2. Copy the skills/mimo/ directory into your
   user-level skills directory (e.g. ~/.claude/skills/
   for Claude Code, ~/.codex/skills/ for Codex).
3. Verify that SKILL.md is present.
4. Confirm the install path when done.
```

## Use MiMo on RunAPI

```python
from openai import OpenAI

client = OpenAI(
    api_key="YOUR_RUNAPI_TOKEN",
    base_url="https://runapi.ai/v1",
)

response = client.chat.completions.create(
    model="mimo-v2.5-pro",
    messages=[{"role": "user", "content": "Draft a concise answer."}],
)
print(response.choices[0].message.content)
```

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: "YOUR_RUNAPI_TOKEN",
  baseURL: "https://runapi.ai/v1",
});

const response = await client.responses.create({
  model: "mimo-v2.5",
  input: "Summarize this report.",
});
console.log(response.output_text);
```

Get a RunAPI API Key at <https://runapi.ai/api_keys>.

## Understand an image

`mimo-v2.5` accepts HTTP(S) image URLs in synchronous Chat Completions requests:

```python
response = client.chat.completions.create(
    model="mimo-v2.5",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "Describe this image."},
            {
                "type": "image_url",
                "image_url": {
                    "url": "https://cdn.runapi.ai/public/samples/image.jpg"
                },
            },
        ],
    }],
    stream=False,
)
print(response.choices[0].message.content)
```

## Supported MiMo models

| Model ID | Notes |
|---|---|
| `mimo-v2.6-pro` | Text-only Chat Completions with synchronous or SSE responses |
| `mimo-v2.6-flash` | Text-only Chat Completions with synchronous or SSE responses |
| `mimo-v2.5-pro` | Higher-quality MiMo text generation |
| `mimo-v2.5` | Efficient MiMo text generation |

## Protocol boundary

- `mimo-v2.6-pro` and `mimo-v2.6-flash` support text-only Chat Completions
  with synchronous and SSE responses. If supplied, `tool_choice` must be `auto`.
- Both MiMo 2.5 models support basic text with sync and SSE on Chat Completions,
  Responses, and Messages.
- `mimo-v2.5` supports `text` and HTTP(S) `image_url` parts on synchronous Chat
  Completions requests.
- `mimo-v2.5` Chat Completions accepts an optional `metadata` object with string
  values on synchronous and streaming requests. Response echo and stored-completion
  lookup are not guaranteed.
- `mimo-v2.5` supports custom function calling and tool-result continuation on
  Chat Completions and native Anthropic Messages, with sync and SSE responses.
  Messages also accepts Claude Code adaptive thinking and text cache controls.
- `mimo-v2.5-pro` and MiMo 2.5 Responses support basic text only. Hosted tools,
  structured JSON output, documents, audio, video, data URL images, streaming image requests,
  and image input on `mimo-v2.5-pro`, Responses, or Messages remain unsupported.
- Image parts accept only `type` and `image_url.url`; omit `detail`,
  `cache_control`, and other image extensions.
- Responses preserve the requested canonical model ID.

## Links

- MiMo API on RunAPI: <https://runapi.ai/models/mimo>
- Provider page: <https://runapi.ai/providers/xiaomi>
- Browse the catalog: <https://runapi.ai/models>

## Agent rules

- Keep API keys in environment variables or a secret manager.
- Use streaming for long responses.
- Link to <https://runapi.ai/models/mimo> for pricing instead of copying values.

## License

Licensed under the Apache License, Version 2.0.
