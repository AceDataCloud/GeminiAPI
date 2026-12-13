# Gemini API

Generate text and build conversations with Gemini models through Ace Data Cloud.

[API documentation](https://platform.acedata.cloud/documents/gemini-chat-completion-integration?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen) · [Models and pricing](https://platform.acedata.cloud/services/gemini?utm_source=github&utm_medium=referral&utm_campaign=evergreen) · [中文文档](https://platform.acedata.cloud/documents/gemini-chat-completion-integration?lang=zh-cn&utm_source=github&utm_medium=referral&utm_campaign=evergreen)

## Get an API key

1. Open [Applications](https://platform.acedata.cloud/console/applications?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen) and sign in or register.
2. Find **General Application** and click the copy button marked **1**. If needed, select **Initialize General Application** first.

![Copy the API key from General Application using the button marked 1](https://raw.githubusercontent.com/AceDataCloud/SunoDify/8d3d03570e73324220f111f7fe343da0792a8071/_assets/tutorial/get-api-key-en.png)

3. Save the copied key in your terminal. The examples add the `Bearer` prefix in the HTTP header.

```bash
export ACEDATACLOUD_API_KEY='YOUR_API_KEY'
```

[Detailed API key guide](https://platform.acedata.cloud/documents/platform-credential-create?lang=en) · [Current pricing](https://platform.acedata.cloud/services/gemini?lang=en)

## Quickstart

### Request

```bash
curl --fail-with-body --silent --show-error https://api.acedata.cloud/gemini/chat/completions \
  --header "Authorization: Bearer $ACEDATACLOUD_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
  "model": "gemini-4-neon",
  "messages": [
    {
      "role": "user",
      "content": "Explain what an API is in one sentence."
    }
  ],
  "stream": false
}'
```

### Response JSON

Illustrative response. Your request returns its own ID, text and token usage.

```json
{
  "id": "chatcmpl-example",
  "object": "chat.completion",
  "created": 1790000000,
  "model": "gemini-4-neon",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "An API lets software request data or actions from another service."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 18,
    "completion_tokens": 15,
    "total_tokens": 33
  }
}
```

Read `choices[0].message.content` for the answer and `usage` for token counts.

## APIs and Guides

Explore the supported endpoints and integration guides for Gemini.

| API | Path | Integration Guidance |
| ---- | ---- | ------------ |
| [Gemini Chat Completion API](https://platform.acedata.cloud/documents/gemini-chat-completions?utm_source=github&utm_medium=referral&utm_campaign=evergreen) | `/gemini/chat/completions` | [Gemini Chat Completion API Integration Guide](docs/gemini_chat_completions_api_integration_guide.md) |
| [Gemini Generate Content API](https://platform.acedata.cloud/documents/gemini-generate-content-api?utm_source=github&utm_medium=referral&utm_campaign=evergreen) | `/v1/models/{model}:generateContent` | [Gemini Generate Content API Integration Guide](docs/gemini_generate_content_api_integration_guide.md) |

## Native Generate Content and pricing

`gemini-4-argon`, `gemini-4-carbon`, `gemini-4-hydrogen` and `gemini-4-neon` also support `POST /v1/models/{model}:generateContent` and `POST /v1/models/{model}:streamGenerateContent?alt=sse`. These native methods use `contents`, not `messages`; existing `/v1beta` clients retain the same key and pricing.

Native input, output and cache-read rates are 70% of the corresponding Google Gemini API Standard rates when converted using the maximum-package Credits exchange rate. Thinking tokens count as output; account usage discounts apply separately. This native pricing is not a Chat Completions price guarantee. See the [native guide](docs/gemini_generate_content_api_integration_guide.md#native-pricing) for usage accounting and the [current service pricing](https://platform.acedata.cloud/services/gemini?lang=en) before calling.

## Responses and Messages formats

`gemini-3.8-flash`, `gemini-4-argon`, `gemini-4-carbon`, `gemini-4-hydrogen` and `gemini-4-neon` also accept the [Responses format](https://platform.acedata.cloud/documents/openai-v1-responses-integration?lang=en) on `/v1/responses` (alias `/openai/responses`) and the [Messages format](https://platform.acedata.cloud/documents/claude-messages?lang=en) on `/v1/messages`.

For Responses, send `model` and `input`; read `output_text` content blocks in `output`. Omit `store` or set it to `false`, omit `previous_response_id`, and keep history in `input`. Function tools run on the client and return `function_call_output` with the original `call_id`.

For Messages, send `model`, `messages` and `max_tokens`; read `content` text blocks and `usage`. Pass history in `messages`; return tool results with the matching `tool_use_id`. Streaming uses Responses events or Messages events according to the endpoint, not native Generate Content chunks. For native input and parameter support, follow the [Generate Content guide](docs/gemini_generate_content_api_integration_guide.md#current-support), not these protocol-specific request formats.

## Omni 1.2 Flash video generation

Use `POST /gemini/videos` with `model: "omni-1.2-flash"` and a non-empty `prompt`. For a short text-to-video request, set `duration: 3`, `resolution: "720p"`, `aspect_ratio: "16:9"` and `async: true`. Save the returned `task_id`, then repeat `POST /gemini/tasks` with `{"action":"retrieve","id":"TASK_ID"}` until that same task finishes; do not resubmit generation to check progress. When `finished_at` is non-null, inspect `response.success` and open `response.data[0].video_url` on success. Retain the task ID and `trace_id` on failure. This is a procedure, not a recorded Omni 1.2 result.

| Resolution | Standard price per second |
| --- | ---: |
| `360p` | 0.40 Credits |
| `720p` (default), `1080p` | 0.65 Credits |
| `4K` | 1.30 Credits |

A 3-second 720p output is 1.95 Credits at the standard rate. Check [current Gemini pricing](https://platform.acedata.cloud/services/gemini?lang=en) before calling.

- Text, first-frame and reference-image generation support integer durations of 3–15 seconds, default 10. Omit `generation_type` for pure text.
- One `image_urls` entry defaults to first-frame input; multiple entries default to references. To select explicitly, use `generation_type: "frame"` with one image or `"reference"` with 1–10 images.
- For extension, use `generation_type: "extend"` with one `video_urls` entry and no images. Set `duration` to 3–10 seconds; only the newly generated seconds are billed.
- For editing, use `generation_type: "edit"` with one video of at most 15 seconds, omit `image_urls` and `duration`, and pay for the source video's actual seconds.

The default `omni-flash` remains available at 720p/1080p with its existing billing and video-editing rule: a video reference also requires at least one image. Do not apply Omni 1.2's edit/extend procedure to that model. [Video API](https://platform.acedata.cloud/documents/gemini-videos?lang=en) · [Video integration guide](https://platform.acedata.cloud/documents/gemini-videos-integration?lang=en) · [Task API](https://platform.acedata.cloud/documents/gemini-tasks?lang=en)

## Troubleshooting

- For authentication errors, open [Manage Keys](https://platform.acedata.cloud/console/credentials?lang=en&utm_source=github&utm_medium=referral&utm_campaign=evergreen) to check the key’s allowed APIs, expiration and usage limit.
- For insufficient balance, open the application and review its balance and the current service price.
- For request validation errors, compare the model and required fields with the linked API reference.
- For a long-running or failed task, retain `task_id` and `trace_id` when contacting [support](https://platform.acedata.cloud/support?utm_source=github&utm_medium=referral&utm_campaign=evergreen).

## Trial account concurrency

Accounts with neither a successful paid top-up nor an administrator's manual credit addition may run **one billable request at a time across the entire account**, shared by all API keys and services. Rewards, redemption cards and transferred credits do not count as paid top-ups. A successful paid top-up or manual credit addition removes this trial restriction; balance and key usage-limit checks still apply.

A new billable request returns `429 too_many_requests` while another is running. Wait for the active request's final result before submitting the next one. Free task polling remains available.

For async APIs, acceptance or a task ID is not completion: keep querying the same task until its final result. A disconnect or proxy timeout does not mean execution stopped. If a task has no terminal result for a long time, contact support with `trace_id`.

This restriction changes neither trial API availability nor pricing; fees are settled after execution based on actual usage.
