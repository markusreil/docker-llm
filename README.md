# llm-local

Local LLM runtime for `ai-01.home.arpa`, optimized for fast prompt prefill on
one-shot coding tasks after the main agent has already done the hard work.

Status: **two runtimes retained** — ROCm llama.cpp baseline (port 8080) and
libstrix Qwen3.6 (port 8000). Everything else tested was discarded.

## Box details

| Item | Value |
| --- | --- |
| Host | `ai-01.home.arpa`, management IP `10.1.1.12` |
| SSH | `ssh -i ~/.ssh/ssh-ansible-lan ansible@ai-01.home.arpa` (passwordless; `ansible` has NOPASSWD sudo and is in `docker`) |
| OS | Debian GNU/Linux 13 (trixie), kernel `7.3.4+deb13-amd64` |
| CPU | AMD Ryzen AI MAX+ 395 (Strix Halo), 16 cores / 32 threads |
| Memory | 124 GiB unified system/GPU memory; 94 GiB swap |
| Storage | 1.7 TB NVMe under LUKS+LVM, mounted at `/` |
| GPU | AMD Radeon 8060S (gfx1151), Strix Halo; `/dev/dri/card0`, `/dev/dri/renderD128` |
| Docker | 26.1.5, overlay2, 32 CPUs / 124.9 GiB visible to containers |
| Kernel params | `amdgpu.gttsize=120000 ttm.pages_limit=30720000 amd_iommu=off amdgpu.cwsr_enable=0 amdgpu.gpu_recovery=1` |

### Access notes

- `ansible` is the bootstrap user (NOPASSWD sudo, in `docker`).
- `/dev/dri/renderD128` is owned by group `render` (gid 992); containers need
  device access (`/dev/dri`) and that gid.
- Model files live under `/srv/llm/models`; runtimes under `/srv/llm/runtimes`.

## Retained runtimes

### 1. ROCm baseline (port 8080)

Image: `kyuz0/amd-strix-halo-toolboxes:rocm-10.0-strix-llama`

Model: `Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf` (GGUF, 17 GB)

Compose: `/srv/llm/runtimes/baseline.compose.yml`

Key flags: `-ngl 99 -c 8192 -fa on -b 4096 -ub 2048`, `HSA_ENABLE_SDMA=0`

Observed (4k prefill / 256-token decode):
- Prefill: ~3009 tok/s
- Decode: ~75 tok/s

### 2. libstrix Qwen3.6 (port 8000)

Image: `ghcr.io/asf0/strix-vllm:latest`

Model: `Qwen/Qwen3.6-35B-A3B-FP8` (FP8, ~35 GB)

Compose: `/srv/llm/runtimes/libstrix-qwen36.compose.yml`

Key env: `GPU_UTIL=0.7`, `MAX_BATCHED_TOKENS=4096`, `MTP=2`, `STRIX_PREFETCH=1`

Observed (4k prefill / 256-token decode):
- Prefill: ~3411 tok/s
- Decode: ~84 tok/s

## Tested and discarded

| Runtime / Model | Result |
| --- | --- |
| llama.cpp Vulkan (official) | Slower prefill (~1562 tok/s at 4k); kept as fallback image only |
| Nathanw toolbox (Vulkan) | Slight regression at 4k, better at 30k; not worth switching |
| libstrix Qwen4-35B-A3B | Hangs during weight loading (ROCm/KFD deadlock on gfx1151) |
| libstrix Qwen3.8-27B AWQ-Int4 | Much slower (581 tok/s prefill, 14.3 tok/s decode) |
| libstrix Gemma 4 26B-A4B (bf16) | Works but slower (2782 tok/s prefill, 26 tok/s decode) |
| libstrix Gemma 4 31B FP8 | Very slow (441 tok/s prefill, 6.8 tok/s decode) |

## Test cases used

- **Prefill throughput**: long code-context prompts at 1k/4k/7k/30k/60k tokens, tiny answer requested.
- **Decode throughput**: small prompt, 256 generated tokens.
- **Concurrency**: 2 parallel requests.
- **Stability**: 30-minute sustained run (planned, not yet executed).
- **Coding quality**: `parse_duration` hidden-test task (passed on Q4_K_M).
- **Long-context retrieval**: needle-in-haystack generator (produced 4096-token haystack).

## Comparison summary

| Metric | ROCm baseline | libstrix Qwen3.6 |
| --- | --- | --- |
| 4k prefill | ~3009 tok/s | ~3411 tok/s |
| 256-token decode | ~75 tok/s | ~84 tok/s |
| Memory (host) | ~19 GiB | ~25 GiB |
| Context tested | 8192 | 8192 |

## Files on `ai-01`

```text
/srv/llm/
  models/          # GGUF / HF cache
  runtimes/        # baseline.compose.yml, libstrix-qwen36.compose.yml, llama-cpp-vulkan.compose.yml
  tests/           # bench.py, concurrency.py, stability.py, retrieval.py, coding_task_1/
  IMPLEMENTATION.md # exact steps and observed results
```

## Quick start

Start ROCm baseline:
```bash
cd /srv/llm/runtimes
docker compose -f baseline.compose.yml up -d
```

Start libstrix Qwen3.6:
```bash
cd /srv/llm/runtimes
docker compose -f libstrix-qwen36.compose.yml up -d
```

Smoke test:
```bash
curl -s http://127.0.0.1:8080/v1/models   # ROCm
curl -s http://127.0.0.1:8000/v1/models   # libstrix
```
## Compose project

Files at repo root: `compose.yml`, `compose.dev.yml`, `env.example`, `.gitignore`.

### Pre-download model (libstrix)

Exact model URLs:

- Qwen3.6-35B-A3B-FP8: https://huggingface.co/Qwen/Qwen3.6-35B-A3B-FP8
- Qwen3-Coder-30B-A3B-Instruct-Q4_K_M: https://huggingface.co/ggml-org/Qwen3-Coder-30B-A3B-Instruct-GGUF/resolve/main/Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf

Avoid runtime download by pre-pulling into the cache volume:

```sh
docker run --rm \
  -v /srv/llm/cache:/cache \
  ghcr.io/asf0/strix-vllm:latest \
  python3 -c "from huggingface_hub import snapshot_download; snapshot_download(repo_id='Qwen/Qwen3.6-35B-A3B-FP8', cache_dir='/cache/huggingface')"
```

### Exception register

- **Model directory bind mount** (`/srv/llm/models` → `/models`): read-only for ROCm, read-write for libstrix (model download/cache). Justified: models are large and shared.

### Run book

```sh
cp env.example .env
chmod 600 .env
docker compose config -q
docker compose up -d --wait
docker compose ps
```

Probe:
```sh
curl -s http://127.0.0.1:8080/v1/models
curl -s http://127.0.0.1:8000/v1/models
```

Tear down:
```sh
docker compose down
```
