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
app.py              Local HTTP server and inference API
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

Use your installed Python executable in the first command if it has a different version. Open http://127.0.0.1:8766. Set `PORT` to use another port.

## Usage

1. **Load a model** — paste a Hugging Face model URL or `owner/model`, then **Download & load**. Downloads can be several gigabytes. For gated models, run `hf auth login` and accept the model terms on Hugging Face first. Only MLX-VLM-supported checkpoints are expected to work; downloading does not convert a model to MLX format. Whether a model fits depends on available memory.
2. **Caption media** — choose an image and generate a caption, or choose a video and start captioning. During playback, frames are sampled, compared to the last captioned frame, and captioned again when the change crosses the sensitivity threshold. Captions are timestamped at the sampled frame. Inference can lag behind playback, so some frames may be skipped. Interval and sensitivity are adjustable in the sidebar. Pausing stops sampling; an in-flight request may still finish.
3. **Follow up** — after a caption appears, use **Follow up** under the output to ask about that scene. Video follow-ups use the latest captioned frame; a new live caption resets the follow-up conversation to that scene. If a reply is only a near-copy of the caption, the app replaces it with a clear “can’t tell” message.

## Notes

- Binds to `127.0.0.1` only and has no authentication
- Do not expose the server to a network
- Only load model repositories you trust; some loaders can execute code from model repos
- Model and Hugging Face caches use disk space until removed manually
