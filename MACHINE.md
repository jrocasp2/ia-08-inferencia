# Machine

- Where: this computer
- Connection: none, the commands run here

## Inventory

- OS: Ubuntu 22.04.5 LTS (Linux 6.8.0-83-generic), x86_64
- CPU: 12th Gen Intel Core i7-1260P, 12 cores (6 P-cores + 6 E-cores), 16 logical threads
- RAM: 16 GB total (~15 GiB); available now: ~7.9 GiB (~8.3 GB, `MemAvailable`)
- GPU: Intel Alder Lake-P Integrated Graphics (Iris Xe), unified/shared memory, no dedicated VRAM
- GPU driver: i915 kernel driver, Mesa 23.2.1 (OpenGL 4.6)
- Disk: 403 GB filesystem, 19 GB free on `/` (96% used)
- Docker: not installed; Docker Compose: not installed
- Inference engines:
  - Ollama 0.40.21 installed and running (`ollama serve`, PID 2228), listening on 127.0.0.1:11434
  - Installed model: `lfm3:1.7b-q4_K_M` (1.1 GB)
  - Python: onnxruntime 1.19.0 installed; no vLLM, llama.cpp or PyTorch found
- GPU compute note: OpenGL/Mesa present; no CUDA/ROCm GPU tooling detected

## Proposal

- Runtime: Docker, CPU only (the official CPU-only `server` image; no CUDA/ROCm/Vulkan, no GPU offload). Port 8000 is free and the existing Ollama server (127.0.0.1:11434), its model, and its memory are left untouched.
- Prerequisite: Docker and Docker Compose are not installed; Docker Engine must be installed before deployment. Disk space is sufficient (see below).
- Engine: llama.cpp v1.2.0 or newer, official Docker image `ghcr.io/ggml-org/llama.cpp:server` (CPU-only, linux/amd64), pinned to the current manifest digest `sha256:2819eb6e66a3748779389ee00ad9fa3b70671db6f066fa259931b732b5e72c10` (image build `b13559`, published 2026-12-21; LFM3 requires v0.8.0 / b11960 or newer and `--reasoning` support is present).
- Model: `LiquidAI/LFM3-1.7B-GGUF`, file `LFM3-1.7B-Q4_K_M.gguf`, quantization Q4_K_M, 1,099,627,808 bytes (1.10 GB / 1.024 GiB).
- Context: 32,768 tokens (`-c 32768`).
- Users at once: 1 (`-np 1` / `--parallel 1`).
- Networking: host port 8000 mapped to container port 8000 (`-p 8000:8000`); `llama-server` listens on `0.0.0.0:8000` inside the container (`--host 0.0.0.0 --port 8000`).
- Reasoning disabled at the model level: `--reasoning off`. This sets the chat template's `enable_thinking=false`, so the assistant prompt is prefilled with an empty `<think></think>` block and the model starts generating the answer directly; it is not output post-filtering or hiding. (LiquidAI notes that LFM3-1.7B may still behave inconsistently with thinking off on reasoning-heavy tasks, but reasoning is not being hidden.)
- Sampling: temperature 0.1, top_k 50, repeat penalty 1.1 (`--temp 0.1 --top-k 50 --repeat-penalty 1.1`).
- Example deployment command (not executed yet):

  ```bash
  docker run -d --name lfm3-llama-cpp \
    -p 8000:8000 \
    -v /path/to/models:/models:ro \
    --restart unless-stopped \
    ghcr.io/ggml-org/llama.cpp:server@sha256:2819eb6e66a3748779389ee00ad9fa3b70671db6f066fa259931b732b5e72c10 \
    -m /models/LFM3-1.7B-Q4_K_M.gguf \
    -c 32768 -np 1 \
    --host 0.0.0.0 --port 8000 \
    --reasoning off \
    --temp 0.1 --top-k 50 --repeat-penalty 1.1
  ```

### Memory calculation

- Available RAM now: ~7.9 GiB (`MemAvailable`; total 15 GiB). Only available RAM is budgeted; Ollama's memory is not counted or touched.
- Model weights: 1,099,627,808 bytes = 1.024 GiB.
- LFM3-1.7B architecture: 24 layers = 13 short-conv layers, 6 full-attention layers, 5 sliding-window attention layers (`sliding_window=256`); 4 KV heads, head dimension 128.
  - Full-attention KV cache, 32,768 tokens, f16 K+V: 6 layers × 2 × 4 heads × 128 dim × 2 bytes × 32,768 tokens = 402,653,184 bytes = 384 MiB.
  - Sliding-window KV cache: 5 layers sized to the window plus batch padding (~768 cells) ≈ 7.5 MiB. Worst case (if the SWA cache were full-size) this would add 320 MiB, so KV cache is 392 MiB typical, 704 MiB absolute upper bound.
  - Conv/recurrent state: 13 layers × 7 cache slots × 2048 hidden × 4 bytes ≈ 0.7 MiB (~1 MiB with overhead).
- Compute/runtime buffers and safety margin: ~0.5–1.0 GiB.
- Total expected RAM: 1.024 GiB weights + 0.392 GiB KV + 0.001 GiB state + ~0.5 GiB buffers ≈ 1.9 GiB; conservative upper bound ≈ 2.75 GiB. This fits in ~7.9 GiB available with more than 5 GiB of headroom.

### Disk calculation

- Free on `/`: 19 GB.
- Model: 1.10 GB. Docker Engine packages: ~0.5 GB. `llama.cpp:server` amd64 image: ~316 MB compressed, ~1 GB uncompressed.
- Total additional disk needed: ~2.5–3 GB, which fits in the 19 GB free.
- Port check: 8000 is currently free (`ss -tlnp`).

## Deployed

- Date: 2026-12-21
- Engine: llama.cpp 1.2.0-dev (build 13559, commit 6a72ead81), official Docker image `ghcr.io/ggml-org/llama.cpp:server` pinned to `sha256:2819eb6e66a3748779389ee00ad9fa3b70671db6f066fa259931b732b5e72c10`
- Model: `LiquidAI/LFM3-1.7B-GGUF`
- Port: 8000
- API key required: no
- Test throughput: 14.97 tokens/s (61 tokens in 4007.34 ms)
