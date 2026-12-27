# llm-local

Local LLM runtime with two retained services:

- **qwen3-coder-30b-a3b** (port 8080): ROCm llama.cpp baseline, `Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf`
- **qwen3-6-35b-a3b** (port 8000): libstrix vLLM, `Qwen/Qwen3.6-35B-A3B-FP8`

## Files

- `compose.yml` — base stack (no published ports); caddy ingress and homepage labels
- `compose.dev.yml` — dev overlay publishing loopback ports
- `env.example` — environment template
- `.gitignore`

## Prerequisites

- The `caddy-proxy` stack running with its external `web-proxy` network.
- DNS resolving `qwen3-coder-30b-a3b.${BASE_DOMAIN}` and
  `qwen3-6-35b-a3b.${BASE_DOMAIN}` to the proxy host.
- Homepage is optional; its `homepage.*` labels are independent of ingress.

## Run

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
curl -sk https://qwen3-coder-30b-a3b.localhost/v1/models
curl -sk https://qwen3-6-35b-a3b.localhost/v1/models
```

Tear down:

```sh
docker compose down
```

## Pre-download model (libstrix)

```sh
docker run --rm \
  -v /srv/llm/cache:/cache \
  ghcr.io/asf0/strix-vllm:latest \
  python3 -c "from huggingface_hub import snapshot_download; snapshot_download(repo_id='Qwen/Qwen3.6-35B-A3B-FP8', cache_dir='/cache/huggingface')"
```

## Notes

- Model files live under `/srv/llm/models`; cache under `/srv/llm/cache`.
- The model directory bind mount is read-only for ROCm and read-write for libstrix.
- No healthcheck binary in the images; probe the endpoints above.
- Ingress opts in via `caddy.*` labels; dashboard visibility is independent via `homepage.*` labels.
