<p align="center">
  <img src="assets/banner.svg" alt="MiniMax H4 / Hailuo 4 ComfyUI Custom Nodes by BeatAPI" width="100%" />
</p>

# MiniMax H4 / Hailuo 4 ComfyUI Custom Nodes — Zero-VRAM Cloud Inference (by BeatAPI)

[![CI](https://github.com/BeatAPI/minimax-h4-comfyui/actions/workflows/ci.yml/badge.svg)](https://github.com/BeatAPI/minimax-h4-comfyui/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/BeatAPI/minimax-h4-comfyui?style=flat-square&color=1258ff)](https://github.com/BeatAPI/minimax-h4-comfyui/releases)
[![Powered by BeatAPI](https://img.shields.io/badge/Powered%20by-BeatAPI-1258ff?style=flat-square)](https://beatapi.io/minimax-h3-api)
[![ComfyUI Custom Nodes](https://img.shields.io/badge/ComfyUI-Custom%20Nodes-10b981?style=flat-square)](https://github.com/BeatAPI/minimax-h4-comfyui)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)

> **Watchlist Notice:** MiniMax has not announced a public Hailuo / MiniMax H4 video API yet. This repository ships ready-to-run BeatAPI integrations targeting live **MiniMax H3** (`minimax-h3`), **MiniMax H3 Normal** (`minimax-h3-normal`), **MiniMax H3 Fast** (`minimax-h3-fast`), and **MiniMax H3 Max** (`minimax-h3-max`), with `BEATAPI_MODEL` overridable on Day 0.

Run **BeatAPI's MiniMax H4 / Hailuo 4 pipeline** (`minimax-h3`) inside ComfyUI with **zero local GPU VRAM** and **zero third-party HTTP dependencies** (built on Python's stdlib `urllib.request`). Local ComfyUI `IMAGE` tensors are encoded to PNG and uploaded automatically via BeatAPI `POST /v1/files`.

- **Live Model Page & Playground:** [beatapi.io/minimax-h3-api](https://beatapi.io/minimax-h3-api)
- **All BeatAPI Models:** [beatapi.io/models](https://beatapi.io/models)
- **Get a BeatAPI API Key:** [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys)

## Architecture

```mermaid
flowchart LR
  A["ComfyUI Canvas (Local IMAGE Tensors)"] --> B["BeatAPI MiniMax H4 Custom Nodes"]
  B -->|"Optional local media"| C["POST /v1/files"]
  C -->|"Public HTTPS URL"| B
  B -->|"Idempotency-Key + model=minimax-h3"| D["POST /v1/videos/tasks"]
  D -->|"task_id"| E["Poll GET /v1/tasks/{id} or Webhook"]
  E -->|"succeeded"| F["MP4 Video URL + Usage Receipt"]
  E -->|"failed / moderated"| G["100% Automatic Refund"]
```

## Included Node & Parameters (`BeatAPIMiniMaxH4VideoNode`)

Category: **`BeatAPI/MiniMax H4`**

- **`BeatAPIMiniMaxH4VideoNode`** — Generates video on BeatAPI (`POST /v1/videos/tasks`), uploads ComfyUI `IMAGE` tensors via `POST /v1/files`, and returns `video_url` + `task_id`.
- **`BeatAPIMiniMaxH4VideoSaver`** — Downloads `video_url` directly into ComfyUI's `output/` folder as a local `.mp4` file (zero external packages) and returns `(file_path, bytes_written)`.

| Input / Output | Direction | Type | Description |
| --- | --- | --- | --- |
| `prompt` | Required | `STRING` | Generation script (up to 5,000 chars). |
| `model` | Required | `ENUM` | Selectable live models: `minimax-h3`, `minimax-h3-normal`, `minimax-h3-fast`, `minimax-h3-max`. |
| `duration` | Required | `INT` | Clip length in whole seconds (4–30s). |
| `resolution` | Required | `ENUM` | Output tier: `480p`, `768p`, `1080p`, `2K`. |
| `aspect_ratio` | Required | `ENUM` | Aspect ratio (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`, `adaptive`). |
| `first_frame` / `last_frame` | Optional | `IMAGE` | Local ComfyUI tensors auto-uploaded to BeatAPI `POST /v1/files`. |
| `reference_video_url` / `reference_audio_url` | Optional | `STRING` | Public HTTPS reference media URLs for omni-modal guidance. |
| `custom_model_override` | Optional | `STRING` | Override model slug at runtime (or set `BEATAPI_MODEL` env var) for Day-0 switching. |
| `video_url` / `task_id` | Output | `STRING` | Final watermark-free MP4 URL and BeatAPI task receipt ID. |

## Installation

### Option 1: Git Clone (Recommended)

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/BeatAPI/minimax-h4-comfyui.git
cd minimax-h4-comfyui
pip install -r requirements.txt
```

Restart ComfyUI and search for **`BeatAPI MiniMax H4`** in the node menu.

### Option 2: API Key Configuration

Create a BeatAPI Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys), then either:
1. Export `BEATAPI_API_KEY="sk-your-beatapi-key"` before launching ComfyUI (recommended so keys are never stored inside saved workflow JSONs), **or**
2. Paste the key directly into the node's optional `api_key` widget for quick testing.

## Ready-to-Import ComfyUI Workflows

Drag and drop any JSON file from [`workflows/`](workflows/) directly onto your ComfyUI canvas:

- [`workflows/text-to-video.json`](workflows/text-to-video.json) — Prompt-only video generation outputting `video_url` and `task_id`.
- [`workflows/image-to-video.json`](workflows/image-to-video.json) — `LoadImage` wired into `first_frame` (uploads automatically to `POST /v1/files`).
- [`workflows/reference-to-video.json`](workflows/reference-to-video.json) — Subject/character consistency template ready for multi-modal reference URLs.

## Production Prompt & Workflow Cookbook (MiniMax H3 / H4 Watchlist)

Live `minimax-h3` is BeatAPI's **highest-margin high-volume video engine**, starting at **$0.02/sec (480p)** and scaling to native **2K ($0.05/sec)**:

### Recipe 1: Ultra-Low-Cost Social & Ad Variant Scaling
- Generate 10 distinct 8-second creative hooks at 768p (**$0.24 each / $2.40 total**):
  > *"Fast-paced tabletop commercial shot of sparkling yuzu tonic pouring over crystal ice cubes in sunlit glassware, crisp fizz and upbeat motion blur."*

### Recipe 2: Native 2K Hero Shots (15s Ceiling)
- Keep `duration <= 15` when selecting `resolution: "2K"` (**$0.05/sec**, `$0.40` per 8s clip):
  > *"Aerial twilight orbit around a glass Nordic cabin glowing warmly amidst snow-covered pines, subtle aurora shimmer overhead, 2K sharp micro-detail."*

### Recipe 3: Tiered Model Selection Across the H3 Family
- `minimax-h3-fast`: fastest turnaround for interactive apps & chatbots.
- `minimax-h3` / `minimax-h3-normal`: balanced daily production default.
- `minimax-h3-max`: highest cinematic detail for flagship brand deliverables.

## Why Use BeatAPI for MiniMax H4?

| Capability | BeatAPI (`minimax-h3`) | Typical Third-Party Wrappers |
| --- | --- | --- |
| **Verified Pay-As-You-Go Rates** | 480p (minimax-h3): **$0.02**/s · 768p (minimax-h3): **$0.03**/s · 1080p (minimax-h3): **$0.047**/s | Often marked up or bundled into expiring credits |
| **Pricing Benchmark** | Ultra-low per-second pricing starting at $0.02/s (480p) and $0.05/s (2K) with zero subscription lock-in | Opaque credit multipliers |
| **Failed / Moderated Jobs** | **100% automatic refund** to balance | Frequently non-refundable |
| **Idempotency & Retries** | Native `Idempotency-Key` header prevents duplicate charges | Rare or manual |
| **Unified Multi-Model Gateway** | One Bearer key unlocks video, image, audio, and LLM routes on `api.beatapi.io` | Separate keys & schemas per vendor |
| **Zero-Code Day-0 Upgrade** | Override `BEATAPI_MODEL` when next-gen model ID ships | Hardcoded routes require rewrites |

## Verified Live BeatAPI Pricing

| Tier | BeatAPI Rate | Notes |
| --- | --- | --- |
| `480p (minimax-h3)` | **$0.02** / second | $0.16 per 8s clip |
| `768p (minimax-h3)` | **$0.03** / second | $0.24 per 8s clip |
| `1080p (minimax-h3)` | **$0.047** / second | $0.376 per 8s clip |
| `2K (minimax-h3)` | **$0.05** / second | $0.40 per 8s clip (up to 15s) |

## Live Gateway Contract & Practical Notes

- **Gateway Base URL:** `https://api.beatapi.io`
- **Create Task Endpoint:** `POST /v1/videos/tasks`
- **Task Status Endpoint:** `GET /v1/tasks/{task_id}`
- **Media Upload Endpoint:** `POST /v1/files` (raw binary body + exact `Content-Type` + explicit `Content-Length`)
- **Default Live Model:** `minimax-h3` (selectable live models: `minimax-h3`, `minimax-h3-normal`, `minimax-h3-fast`, `minimax-h3-max`)
- 480p, 768p, and 1080p support up to 30 seconds; 2K outputs support up to 15 seconds.
- Multimodal reference ceiling: up to 9 images + 3 videos + 3 audio files (`@image1`, `@video1`, `@audio1`).
- Audio references must be paired with at least one visual reference.
- Switch between `minimax-h3`, `minimax-h3-fast`, and `minimax-h3-max` via a single `model` parameter.

## Troubleshooting & HTTP Status Codes

| HTTP Status | Meaning | How to Fix |
| --- | --- | --- |
| `401 Unauthorized` | Missing or invalid `BEATAPI_API_KEY` | Generate or rotate your Bearer key at [beatapi.io/dashboard/apikeys](https://beatapi.io/dashboard/apikeys). |
| `402 Payment Required` | Insufficient USD balance for selected tier | Top up your BeatAPI balance; failed jobs are refunded automatically. |
| `413 / 415` | Upload file exceeds size limit or unsupported MIME | Keep images/audio ≤ 50 MB and videos ≤ 100 MB; send raw bytes with exact `Content-Type` & `Content-Length`. |
| `422 Unprocessable Entity` | Parameter outside live model contract | Verify resolution, aspect ratio, duration, and reference counts against the live model spec. |
| `429 Too Many Requests` | Short-term burst rate limit hit | Respect `Retry-After` and reuse the same `Idempotency-Key` when retrying safely. |
| `status: "failed"` | Upstream render or safety check failed | Inspect `task.error.message`; BeatAPI automatically refunds failed tasks. |

## Frequently Asked Questions (FAQ)

### 1. Is MiniMax H4 / Hailuo 4 officially released yet?
No. MiniMax (Hailuo AI) has not launched a confirmed public `minimax-h4` API endpoint yet. Rather than shipping fake placeholders, this ComfyUI custom node pack runs today against BeatAPI’s live **`minimax-h3`** production route and lets you switch on Day 0 via `BEATAPI_MODEL`.

### 2. How much does it cost to run MiniMax H4 via BeatAPI?
Live MiniMax H3 on BeatAPI: 480p $0.02/s ($0.16/8s) · 768p $0.03/s ($0.24/8s) · 1080p $0.047/s ($0.38/8s) · 2K $0.05/s ($0.40/8s). There is no monthly seat subscription—you only pay for succeeded output seconds.

### 3. How do I switch models when a new MiniMax H4 model ID launches?
Set `BEATAPI_MODEL=<new-model-id>` (or pass the `model` parameter directly in your ComfyUI custom node pack). Because BeatAPI normalizes `POST /v1/videos/tasks` and `GET /v1/tasks/{task_id}`, your integration keeps working without rewriting request or polling logic.

### 4. Does this support reference images, videos, audio, and watermark-free output?
Yes. Live `minimax-h3` accepts up to **9 reference images**, **3 reference videos**, and **3 audio files** (@image1, @video1, @audio1) with resolutions up to **2K** and clean watermark-free MP4 output.

### 5. Do I get charged if a generation fails or hits content moderation?
No. BeatAPI automatically refunds 100% of the task charge when a job ends in `failed` or `canceled` status, and every `POST` request includes an `Idempotency-Key` to prevent duplicate billing on network retries.

### 6. Do I need a local GPU with high VRAM to run these ComfyUI nodes?
No. All inference runs remotely on BeatAPI’s infrastructure. Your ComfyUI machine only converts input `IMAGE` tensors to PNG and uploads them to `POST /v1/files` using Python’s built-in `urllib.request` (zero extra HTTP dependencies).

## Running Tests

```bash
python3 -m unittest discover -s tests -v
```

Verifies node registration (`NODE_CLASS_MAPPINGS`), input schema integrity, URL extraction, and all workflow JSON files without making live network calls.

## Related BeatAPI Projects

- **MiniMax H3 API Pricing & Provider Comparison:** [beatapi.io/blog/minimax-h3-api-pricing](https://beatapi.io/blog/minimax-h3-api-pricing)
- **MiniMax H3 Multimodal Reference Tutorial:** [beatapi.io/blog/minimax-h3-multimodal-reference-tutorial](https://beatapi.io/blog/minimax-h3-multimodal-reference-tutorial)
- **MiniMax H3 Prompt Guide:** [beatapi.io/blog/minimax-h3-prompt-guide](https://beatapi.io/blog/minimax-h3-prompt-guide)
- **Live BeatAPI Model Page & Playground:** [beatapi.io/minimax-h3-api](https://beatapi.io/minimax-h3-api)
- **MiniMax H3 Max API:** [beatapi.io/minimax-h3-max-api](https://beatapi.io/minimax-h3-max-api)
- **BeatAPI Model Directory:** [beatapi.io/models](https://beatapi.io/models)
- **MCP Server (Claude / Cursor / Glama):** [BeatAPI/minimax-h4-mcp](https://github.com/BeatAPI/minimax-h4-mcp)
- **n8n Community Node:** [BeatAPI/n8n-nodes-minimax-h4](https://github.com/BeatAPI/n8n-nodes-minimax-h4)
- **Python / Node.js / cURL Starter Kit:** [BeatAPI/minimax-h4-api](https://github.com/BeatAPI/minimax-h4-api)
- **BeatAPI CLI & Agent Skill:** [BeatAPI/beatapi-cli](https://github.com/BeatAPI/beatapi-cli) · [BeatAPI/beatapi-skill](https://github.com/BeatAPI/beatapi-skill)

## License

MIT — see [LICENSE](LICENSE).
