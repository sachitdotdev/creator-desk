<div align="center">
  <h1>ðŸŽ¬ CreatorDesk</h1>
  <p><b>An AI-powered, autonomous short-form video editing pipeline.</b></p>

  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=for-the-badge&logo=ffmpeg&logoColor=white" />
</div>

<br/>

## ðŸ“– Overview

CreatorDesk takes raw long-form video, transcribes it, uses a local LLM to find the most viral 60+ second moments, and renders them into vertical (9:16) TikTok/Reels-ready clips with dynamic captions and zoom effects.

> *"I built this to solve the bottleneck of manual short-form editing, leveraging local AI to run entirely offline and eliminate API costs."*

## ðŸ“¸ Screenshots

<div align="center">
  <img src="https://github.com/user-attachments/assets/53c0d8d2-0a0c-4573-b102-ddc5e6fb1faa" alt="CreatorDesk Dashboard" width="80%" />
</div>

<br/>

## âœ¨ Key Features

- **ðŸ§  AI Clip Selection:** Uses a local Map-Reduce chunking strategy to analyze entire videos without blowing up the context window.
- **ðŸ’° Monetization Ready:** Enforces a minimum 60-second duration for every clip to qualify for TikTok Creator Rewards.
- **ðŸŽ¥ Dynamic Rendering:** Uses FFmpeg to crop to 9:16, apply a slow Ken Burns zoom, and burn in dynamic ASS karaoke captions.
- **ðŸ’» Modern Dashboard:** A React + Vite + Tailwind CSS UI with live status polling and clip filtering.
- **ðŸ¤– Autonomous Agents:** Configured with the root `AGENTS.md`, custom Microagents, and Stop Hooks to allow AI to safely contribute to the codebase.

## ðŸ—ï¸ Architecture Overview

CreatorDesk runs two parallel pipelines:

1. **Audio Pipeline:** Raw audio is transcribed using **faster-whisper**. The transcript is chunked, and an AI agent analyzes each chunk to identify engaging moments.
2. **Video Pipeline:** The original video is processed simultaneously. The moments identified by the audio pipeline guide the clipping process.
3. **Final Assembly:** Clips are rendered vertically (9:16) with dynamic effects, captions, and zoom, ready for platform distribution.

## ðŸ› ï¸ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Backend** | Python 3.11+, FastAPI, Uvicorn, SQLAlchemy, SQLite |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS |
| **LLM Inference** | Ollama (Qwen 2.5 Coder) or vLLM |
| **Audio Processing** | faster-whisper (VAD & Transcription) |
| **Video Rendering** | FFmpeg, OpenCV |

## ðŸš€ Local Setup

### 1. Prerequisites

- Python 3.11+
- Node.js 18+
- [FFmpeg](https://ffmpeg.org/) installed and added to your system PATH.
- [Ollama](https://ollama.com/) installed and running.

### 2. Model Setup (Ollama)

Create the agent model with a large context window:

```bash
echo FROM qwen2.5-coder:14b > Modelfile
echo PARAMETER num_ctx 32768 >> Modelfile
echo PARAMETER num_predict 8192 >> Modelfile
ollama create qwen-agent -f Modelfile
```

### 3. Backend Setup

```bash
cd backend
python -m venv venv
# Windows: venv\Scripts\activate
# Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```

### 4. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

Open your browser and navigate to `http://localhost:5173` (or the port Vite provides). The app connects to the backend API at `http://localhost:8001`.

## ðŸ§  LLM model setup

> The Ollama / port-8001 instructions above are legacy. The pipeline now uses a
> local vLLM server as described here.

CreatorDesk does not call a hosted LLM API. It runs a local **vLLM** server
(OpenAI-compatible, `http://127.0.0.1:8002/v1`), started automatically by
`start.bat` through `services\vllm\start_vllm.bat`. Readiness is checked at
`GET http://127.0.0.1:8002/health`.

**Model location.** The model directory is passed to vLLM as `--model` and is
controlled by the `VLLM_MODEL` environment variable. Set it in either:

- the gitignored `launcher.env.local.bat` (copy `launcher.env.local.bat.example`
  and uncomment/adjust the `VLLM_MODEL` line), or
- your shell environment before running `start.bat`.

If `VLLM_MODEL` is empty or unset, `services\vllm\start_vllm.bat` falls back to
its built-in default path, so an existing setup keeps working unchanged.

**GPU memory.** The VRAM budget is the `--gpu-memory-utilization` flag in the
`services\vllm` launch script (currently `0.60`). Expected hardware: a **12 GB
GPU** runs the default AWQ model at `--gpu-memory-utilization 0.60` alongside the
Whisper and face-tracking stages. Adjust that flag to match your card.

**Where the model comes from.** The model served at runtime is a local directory
named `meissa-7b-awq`. It is produced from the public base model repo
[`Orion-zhen/Meissa-Qwen2.5-7B-Instruct`](https://huggingface.co/Orion-zhen/Meissa-Qwen2.5-7B-Instruct)
using the AWQ (W4A16) quantization recipe in `backend/quantize_meissa.py` (its
calibration dataset is `neuralmagic/calibration`). To obtain it:

1. Download the base model from the Hugging Face repo linked above.
2. Install `transformers`, `datasets` and `llmcompressor`, adjust `model_id` and
   `output_dir` in `backend/quantize_meissa.py`, then run
   `python backend/quantize_meissa.py` (about 10-15 minutes). It writes the
   `meissa-7b-awq` directory.
3. **Ensure the local vLLM runtime is present (prerequisite).** The
   `services\vllm` directory â€” containing `start_vllm.bat` and the bundled
   Python/vLLM runtime â€” is **gitignored** because it is too large for git
   (`services/vllm/` in `.gitignore`). A fresh clone therefore does not include
   it, and it must be present at the repository root before you run `start.bat`;
   otherwise the launcher has no vLLM server to start. The layout expected by
   `start.bat` is `services\vllm\start_vllm.bat`, which launches vLLM **0.27.1**
   from a bundled **Python 3.13** on native Windows (no WSL/Docker) and serves
   the OpenAI-compatible API on port **8002**.

   > **Runtime setup: TBD** â€” the exact procedure for creating this bundled
   > runtime (install commands / bootstrap script) is not documented in this
   > repository. No install commands are given here; only the facts stated
   > above are known.
4. Point `VLLM_MODEL` at that directory (or rely on the fallback) and run
   `start.bat`.

> **Download link for the pre-quantized `meissa-7b-awq` build: TBD** â€” the AWQ
> artifact itself is not published in this repository; reproduce it with the
> script above. **License:** none documented in this repository â€” check the base
> model's Hugging Face card before use.

**Using a different OpenAI-compatible model.** Point `VLLM_MODEL` at any model
directory vLLM can serve, and update the model *name* the backend sends with each
request: the default `meissa-7b-awq` lives in
`backend/app/services/llm_service.py` (`self.model = model or "meissa-7b-awq"`).
The `OLLAMA_MODEL` value in `backend/app/core/config.py` is vestigial and no
longer used by the vLLM pipeline. Keep the name consistent with what vLLM reports
at `GET /v1/models`.

## ðŸ§© Model files

The face-tracking stage needs a YOLOv8 face-detection weights file in addition
to the LLM model described above. This file is **not part of the repository**
(it is gitignored because of its size), so a fresh clone will not include it.

- **Default expected location:** `backend/yolov8n-face.pt` (repo-relative to
  `backend/`, resolved in `backend/app/core/paths.py` as `FACE_MODEL`).
- **Override:** set the `FACE_MODEL_PATH` environment variable to point at a
  weights file elsewhere on your machine; that path is used instead of the
  default.
- **Source / provenance:** the weights are a YOLOv8n face-detection model used
  with the `ultralytics` YOLO library. **Download link: TBD** â€” no source URL
  or download instructions for this file are documented in the repository or
  its git history, so none are given here.

If the file is missing, the face tracker falls back to a plain center crop
(tracking is disabled) rather than failing.

## ðŸ“‚ Project Structure

- **`backend/`**: FastAPI application (Python, uvicorn)
- **`frontend/`**: React dashboard (npm, vite)
- **`backend/app/api/`**: API route handlers
- **`backend/app/services/`**: Core business logic (llm, render, whisper)
- **`frontend/src/`**: React components, API wrappers
- **`AGENTS.md`**: root AI agent configuration guide

---

<div align="center">
  <i>Built by <a href="https://github.com/sachitdotdev">Sachit Jaswal</a></i>
</div>
