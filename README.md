# Caption Studio

Local image and video captioning for Apple Silicon. Inference runs through [MLX-VLM](https://github.com/Blaizzy/mlx-vlm); model files download from Hugging Face into `.models/`. Media stays on the Mac.

## Features

- Load an MLX-compatible vision-language model from a Hugging Face URL or `owner/model` ID
- Caption still images with a customizable instruction prompt
- Caption video during playback by sampling frames on an interval and only re-captioning when the scene changes enough
- Ask follow-up questions about the latest captioned scene once a caption exists
- Localhost-only HTTP UI (`app.py` + `static/`)

Default model: `mlx-community/Qwen2-VL-2B-Instruct-4bit`

## Project layout

```
app.py              Local HTTP server, UI routes, and inference
api.py              OpenAI-compatible /v1 routes
model_loader.py     Shared model load, release, and idle timeout
requirements.txt    Python dependencies
static/
  index.html        UI
  app.js            Client logic
  style.css         Styles
.models/            Downloaded model snapshots (created at runtime)
```

After a caption is generated, you can ask follow-up questions about the latest captioned scene. Answers stay grounded in that image; if the model only repeats the caption instead of answering, the app replaces that reply with a clear “can’t tell” message.

## Setup

Python 3.10+ on Apple Silicon:

```sh
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

If `.venv` is already set up on this machine, start with:

```sh
.venv/bin/python app.py
```

Use your installed Python executable in the first command if it has a different version. Open http://127.0.0.1:8765. Set `PORT` to use another port.

## Usage

1. **Load a model** — paste a Hugging Face model URL or `owner/model`, then **Download & load**. Downloads can be several gigabytes. For gated models, run `hf auth login` and accept the model terms on Hugging Face first. Only MLX-VLM-supported checkpoints are expected to work; downloading does not convert a model to MLX format. Whether a model fits depends on available memory.
2. **Caption media** — choose an image and generate a caption, or choose a video and start captioning. During playback, frames are sampled, compared to the last captioned frame, and captioned again when the change crosses the sensitivity threshold. Captions are timestamped at the sampled frame. Inference can lag behind playback, so some frames may be skipped. Interval and sensitivity are adjustable in the sidebar. Pausing stops sampling; an in-flight request may still finish.
3. **Follow up** — after a caption appears, use **Follow up** under the output to ask about that scene. Video follow-ups use the latest captioned frame; a new live caption resets the follow-up conversation to that scene. If a reply is only a near-copy of the caption, the app replaces it with a clear “can’t tell” message.

## Notes

- Binds to `127.0.0.1` only and has no authentication
- Do not expose the server to a network
- Only load model repositories you trust; some loaders can execute code from model repos
- Model and Hugging Face caches use disk space until removed manually

## OpenAI-compatible API

Run `python app.py` as usual. The UI and API share one model and inference lock.

Base URL: `http://127.0.0.1:8765/v1`. Supports `GET /v1/models` and
`POST /v1/chat/completions`. Use the Hugging Face `owner/model` ID as `model`.
Send one user message with a base64 `image_url` and optional text; a preceding
system message is also supported. Only non-streaming, single-image requests are
supported. `max_tokens` accepts 1–512 (default 100).

Models load from `.models/` on first request and are released after 5 minutes
without UI or API inference. The next request reloads them; requesting a different
model replaces the resident model. API requests never download models: missing models return HTTP 404 with
`error.code: model_not_found`. Download through the app first.
Set `MODEL_IDLE_TIMEOUT` (seconds) and `PORT` to override defaults.

The API is localhost-only, without authentication. With an OpenAI client, use a
placeholder API key.
