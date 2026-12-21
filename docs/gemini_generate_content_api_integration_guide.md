# Gemini Generate Content API Application and Usage

Google Gemini is a very powerful AI conversation system that can generate smooth and natural replies in just a few seconds by inputting prompts. This document mainly describes the usage of the Gemini Generate Content API, which is Google's official native API format, supporting both `generateContent` and `streamGenerateContent` endpoints.

New integrations use `/v1` for both generation methods. Existing clients can continue to use `/v1beta` with the same Ace Data Cloud key and pricing.

## Difference from Chat Completions API

The Gemini Generate Content API uses Google's official native request format (`contents` field), rather than the OpenAI-compatible format (`messages` field). If you are already using the Google Gemini SDK or are familiar with the official API format, you can use this API directly without modifying the request format.

## Current Support

The native endpoints accept text, image, video, and audio inputs, with media supplied through `inlineData` or `fileData`, as well as thinking configuration and custom function declarations. Audio output, built-in tools, and explicit context caching do not have a uniform availability guarantee; behavior depends on the specific model's actual response.

Use `gemini-4-neon` in the Chat Completions `model` field or the native `generateContent` URL. Thinking tokens count toward output usage.

`gemini-4-argon`, `gemini-4-carbon`, `gemini-4-hydrogen` and `gemini-4-neon` are available on both native generation methods. Model specifications do not establish that every input type or optional parameter has been verified on this platform; follow the published native contract and check the actual response. Carbon and Hydrogen support implicit caching only; thinking tokens are billed at the output rate.

For files such as audio submitted through `fileData.fileUri`, use an HTTPS URL that is directly accessible without a login. Keep signed URLs valid for the entire request processing time. Non-streaming audio analysis returns only after the model finishes processing and may take more than 90 seconds. Set a sufficiently long total client timeout for the file size and use case so the connection is not closed while the server is still processing.

## Get an API key

1. Open [Applications](https://platform.acedata.cloud/console/applications?lang=en) and sign in or register.
2. Find **General Application** and click the copy button marked **1**. If needed, select **Initialize General Application** first. Confirm service access and sufficient balance.

![Copy the API key from General Application using the button marked 1](https://raw.githubusercontent.com/AceDataCloud/SunoDify/8d3d03570e73324220f111f7fe343da0792a8071/_assets/tutorial/get-api-key-en.png)

3. Use the copied key as `YOUR_API_KEY` in the examples. Keep it on your server.

[Detailed API key guide](https://platform.acedata.cloud/documents/platform-credential-create?lang=en) · [API reference](https://platform.acedata.cloud/documents/gemini-generate-content-api?lang=en) · [Current pricing](https://platform.acedata.cloud/services/gemini?lang=en)

## Basic Usage

### Non-Streaming

Send a POST request to `/v1/models/{model}:generateContent`:

```bash
curl -X POST "https://api.acedata.cloud/v1/models/gemini-2.5-flash:generateContent" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      {
        "role": "user",
        "parts": [
          {
            "text": "Hello, please introduce yourself"
          }
        ]
      }
    ]
  }'
```

Example return result:

```json
{
  "candidates": [
    {
      "content": {
        "role": "model",
        "parts": [{"text": "Hello! I am a large language model, trained by Google."}]
      },
      "finishReason": "MAX_TOKENS"
    }
  ],
  "usageMetadata": {
    "promptTokenCount": 5,
    "candidatesTokenCount": 16,
    "thoughtsTokenCount": 492,
    "totalTokenCount": 513
  },
  "usage": {
    "prompt_tokens": 5,
    "completion_tokens": 16,
    "total_tokens": 513,
    "thoughts_tokens": 492,
    "cost": {
      "amount": 0.00245943156744,
      "currency": "credit",
      "list_amount": 0.002673295182
    }
  },
  "modelVersion": "gemini-2.5-flash",
  "model": "gemini-2.5-flash"
}
```

`usageMetadata` preserves the native Gemini token fields. Ace Data Cloud also returns a normalized `usage` object; read the per-call charge from `usage.cost` across model protocols. The `cost` preview is optional: if pricing is temporarily unavailable, the model response still succeeds and returns token usage without `cost`. The finalized usage record remains authoritative.

### Native pricing

For `gemini-4-argon`, `gemini-4-carbon`, `gemini-4-hydrogen` and `gemini-4-neon`, both `generateContent` and `streamGenerateContent` use native-interface pricing. Input, output and cache-read rates are **40% of the corresponding Google Gemini API Standard rates**, converted using the maximum-package Credits exchange rate. Account usage discounts apply separately; use each protocol's published pricing rather than applying the native ratio to other endpoints.

- Cached prompt tokens are included in prompt usage; cache hits are charged at the cache-read rate instead of being charged again as uncached input.
- Visible completion tokens and thinking tokens are both charged at the output rate.
- Tool-use prompt tokens are separate input usage and are charged at the input rate.

For Argon and Carbon, the Google Standard baseline per million tokens is $4 for input (including audio input), $20 for output, and $0.20 for cache reads (including cached audio). The native API applies the 40% rate and Credits conversion above. Check [current Gemini pricing](https://platform.acedata.cloud/services/gemini?lang=en) and [Google Gemini API pricing](https://aistudio.google.com/docs/pricing). `usage.cost` is an optional preview, not the finalized bill.

### Streaming

Send a POST request to `/v1/models/{model}:streamGenerateContent?alt=sse`:

```bash
curl -X POST "https://api.acedata.cloud/v1/models/gemini-2.5-flash:streamGenerateContent?alt=sse" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "contents": [
      {
        "role": "user",
        "parts": [
          {
            "text": "Write a short poem about spring"
          }
        ]
      }
    ]
  }'
```

Streaming responses return content incrementally in SSE (Server-Sent Events) format. Intermediate events normally contain only incremental content. The terminal event with authoritative token counts includes both native `usageMetadata` and normalized `usage`, with the charge at `usage.cost`:

```text
data: {"candidates":[{"content":{"parts":[{"text":"Hello!"}],"role":"model"},"index":0}],"modelVersion":"gemini-3.1-flash-lite","model":"gemini-3.1-flash-lite"}

data: {"candidates":[{"content":{"parts":[],"role":"model"},"finishReason":"STOP","index":0}],"usageMetadata":{"promptTokenCount":7,"candidatesTokenCount":89,"totalTokenCount":96},"usage":{"prompt_tokens":7,"completion_tokens":89,"total_tokens":96,"cost":{"amount":0.00026161075472,"currency":"credit","list_amount":0.000284359516}},"modelVersion":"gemini-3.1-flash-lite","model":"gemini-3.1-flash-lite"}

```

The stream ends when the connection closes; native Gemini streams do not send `data: [DONE]`. If the terminal price preview is unavailable, `usage` still contains token counts but omits `cost`.

## Supported Models

| Model Name | Description |
|---------|------|
| `gemini-4-argon` | Deep reasoning model supported on `generateContent` and streaming generation |
| `gemini-4-carbon` | Native ordinary and streaming generation; implicit caching only |
| `gemini-4-hydrogen` | Native ordinary and streaming generation; implicit caching only |
| `gemini-4-neon` | Native ordinary and streaming generation; thinking tokens count as output |
| `gemini-2.5-flash` | Excellent cost-performance ratio, suitable for high-volume low-latency tasks |
| `gemini-2.5-pro` | Most advanced model, deep reasoning for complex tasks |
| `gemini-2.5-flash-lite` | Fastest and most economical multi-modal model |
| `gemini-3-flash-preview` | Frontier-level performance with lower cost |
| `gemini-3.1-pro` | Advanced intelligence with powerful agent and coding capabilities |
| `gemini-2.0-flash` | Second-generation main model |

For `gemini-4-argon`, thinking and visible text share the output budget. Google recommends at least 32,768 output tokens for ordinary tasks; configure `generationConfig.maxOutputTokens` for your workload and check `finishReason`. This is a recommendation, not a minimum accepted request value. The model ignores `temperature`, `topP`, and `topK` and supports only implicit caching; do not create or reference explicit cached content. These endpoints do not provide the background long-output or server-side session features of Google's separate Interactions API.

## Generate or edit images with Nano Banana

Put the native model ID in `POST /v1/models/{model}:generateContent`. Existing `/v1beta` clients can use the same model IDs. Set `generationConfig.imageConfig.imageSize` to a size supported by the model; omitting it selects `1K`.

| Model | Native model ID | Supported sizes | Credits per successful output |
|---|---|---|---:|
| Nano Banana | `gemini-2.5-flash-image` | 1K | 0.14 |
| Nano Banana 2 | `gemini-3.1-flash-image` | 512px, 1K, 2K, 4K | 0.28 |
| Nano Banana Pro | `gemini-3-pro-image` | 1K, 2K, 4K | 0.35 |
| Nano Banana 2 Lite | `gemini-3.1-flash-lite-image` | 1K | 0.14 |
| Nano Banana 2.1 | `gemini-nano-banana-2.1` | 1K, 2K, 4K | 0.20 |
| Nano Banana 3 | `gemini-nano-banana-3` | 1K, 2K, 4K, 8K | 1K/2K: 0.28; 4K: 0.44; 8K: 0.71 |

Nano Banana 2 also accepts `512` or `0.5K` for 512px; 2 Lite also accepts `1024px` for 1K. For streaming image responses (`:streamGenerateContent?alt=sse`), use Nano Banana, Nano Banana 2, or Nano Banana Pro. The other three image models use non-streaming `generateContent` only.

To generate a square image, submit this request using your application key:

```bash
curl --fail-with-body --silent --show-error \
  'https://api.acedata.cloud/v1/models/gemini-nano-banana-2.1:generateContent' \
  --header 'Authorization: Bearer YOUR_API_KEY' \
  --header 'Content-Type: application/json' \
  --data '{
    "contents": [{"role": "user", "parts": [{"text": "Product photo of a blue ceramic mug on a white background."}]}],
    "generationConfig": {
      "responseModalities": ["IMAGE"],
      "imageConfig": {"imageSize": "1K", "aspectRatio": "1:1"}
    }
  }' --output response.json
```

After a successful request, decode the returned image Parts from `candidates[].content.parts[].inlineData.data`. Use each Part's `inlineData.mimeType` to select the file type, and skip Parts marked `thought: true`:

```python
import base64
import json
import mimetypes
from pathlib import Path

response = json.loads(Path("response.json").read_text())
for candidate in response.get("candidates", []):
    for index, part in enumerate(candidate.get("content", {}).get("parts", [])):
        image = part.get("inlineData")
        if image and not part.get("thought") and image["mimeType"].startswith("image/"):
            extension = mimetypes.guess_extension(image["mimeType"]) or ".img"
            Path(f"mug-{index}{extension}").write_bytes(base64.b64decode(image["data"]))
```

To edit a reference, use the same route. Add an `inlineData` Part with the reference's `mimeType` and Base64 `data` alongside the text Part describing the edit. For multi-turn edits, preserve the original Part order and `thoughtSignature` fields in the history.

Omit `generationConfig.candidateCount` or set it to `1`. Image output is requested by default; if you specify `responseModalities`, it must include `IMAGE` and can also include `TEXT`. Billing is once per successful image result at the selected size, including when a layered result contains multiple image Parts. Text-only responses or requests that produce no image do not incur an image charge. Check [current pricing](https://platform.acedata.cloud/services/gemini?lang=en) before calling.

## Advanced Features

### System Instructions

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "Hello"}]
    }
  ],
  "systemInstruction": {
    "parts": [{"text": "You are a professional poet. All replies should be in poetic form."}]
  }
}
```

### Generation Configuration

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "Tell me a story"}]
    }
  ],
  "generationConfig": {
    "temperature": 0.7,
    "maxOutputTokens": 1024,
    "topP": 0.9,
    "topK": 40
  }
}
```

### JSON Mode

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "List three cities and their populations"}]
    }
  ],
  "generationConfig": {
    "responseMimeType": "application/json",
    "responseSchema": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "city": {"type": "string"},
          "population": {"type": "integer"}
        }
      }
    }
  }
}
```

### Internal Thinking and Thought Summaries

Internal model thinking and returning thought summaries are separate settings:

- `generationConfig.thinkingConfig.thinkingBudget` or `thinkingLevel` controls the internal thinking budget or depth. Supported fields and values depend on the model.
- `generationConfig.thinkingConfig.includeThoughts` controls whether thought summaries are returned and defaults to `false`. When omitted or set to `false`, both ordinary JSON and SSE streaming responses filter text marked `thought: true`. Only an explicit boolean `true` retains that text.

When `includeThoughts` is omitted, the API sends `false` to generation models that support thinking configuration. Explicit values, thinking budgets and levels are preserved. The API does not automatically add this field for `gemini-2.5-flash-image`, which does not support thinking configuration, or add generation configuration to `countTokens` requests.

Hiding summaries does not disable internal thinking or guarantee fewer thinking tokens. If unrequested thought text is still returned by the model, the API filters it from both JSON and SSE output while preserving normal answers, signatures and actual usage.

To request summaries, explicitly opt in as follows. Even with this setting enabled, a model may not produce an available summary:

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "Explain quantum entanglement"}]
    }
  ],
  "generationConfig": {
    "thinkingConfig": {
      "includeThoughts": true
    }
  }
}
```

`thoughtSignature` is encrypted state needed for subsequent turns, not thought-summary text, and is not controlled by `includeThoughts`. Signatures may appear on normal answers, function calls or empty-text Parts. Filtering thought text preserves the signature and other fields on the same Part, so a response may still contain Parts with a signature but no text. When maintaining conversation history manually, preserve Part order and signature placement; do not move or merge signatures.

`usageMetadata` and normalized `usage` still report actual usage. Hiding summaries does not reset `thoughtsTokenCount` or eliminate thinking-token charges; billing follows actual usage and current pricing rules.

### Function Calling

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "What is the weather like in London right now?"}]
    }
  ],
  "tools": [
    {
      "functionDeclarations": [
        {
          "name": "get_weather",
          "description": "Get weather information for a specified city",
          "parameters": {
            "type": "object",
            "properties": {
              "city": {
                "type": "string",
                "description": "City name"
              }
            },
            "required": ["city"]
          }
        }
      ]
    }
  ]
}
```

### Multi-turn Conversation

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [{"text": "Hello, my name is John"}]
    },
    {
      "role": "model",
      "parts": [{"text": "Hello John! Nice to meet you."}]
    },
    {
      "role": "user",
      "parts": [{"text": "What is my name?"}]
    }
  ]
}
```

### Image Understanding

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [
        {"text": "Describe this image"},
        {
          "inlineData": {
            "mimeType": "image/jpeg",
            "data": "base64_encoded_image_data..."
          }
        }
      ]
    }
  ]
}
```

## Safety Settings

You can control content filtering via `safetySettings`:

```json
{
  "contents": [...],
  "safetySettings": [
    {
      "category": "HARM_CATEGORY_HARASSMENT",
      "threshold": "BLOCK_ONLY_HIGH"
    }
  ]
}
```

## Error Handling

| HTTP Status Code | Meaning |
|------------|------|
| 400 | Invalid request parameters |
| 401 | Authentication failed, please check Token |
| 403 | Content blocked by safety filter |
| 429 | Too many requests |
| 500 | Internal server error |
