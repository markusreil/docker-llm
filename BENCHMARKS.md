# Benchmark Results — ai-01.home.arpa

Baseline: Qwen3-Coder-30B-A3B-Instruct, `Q4_K_M`, llama.cpp `server-vulkan`,
8192 context, all layers offloaded (`-ngl 99`), flash attention on,
batch 2048 / micro-batch 512.

Hardware: AMD Ryzen AI MAX+ 395, Radeon 8060S (gfx1151), 124 GiB unified
memory, Debian 13, kernel 7.3.4.

## Cold prefill (unique prompt per run, no prompt-cache hit)

| Target tokens | Prompt tokens | Prompt ms | Prompt tok/s | Decode tok/s (8 tokens) |
| ---: | ---: | ---: | ---: | ---: |
| 1024 | 1191 | 779.99 | 1526.94 | 70.49 |
| 4096 | 4550 | 2913.79 | 1561.54 | 62.56 |
| 7000 | 7725 | 5805.13 | 1330.72 | 55.72 |

## Concurrency

2 parallel requests, 256-token-ish prompts, 16 generated tokens each:

- Wall time: 0.671 s
- Per request prompt throughput: ~745 tok/s
- Per request decode throughput: ~62.5 tok/s

## Large context (32768 configured, `--no-cache-prompt`)

| Target tokens | Prompt tokens | Prompt ms | Prompt tok/s | Decode tok/s (8 tokens) |
| ---: | ---: | ---: | ---: | ---: |
| 28000 | 30685 | 43496.04 | 705.47 | 16.36 |

Memory after loading 32768-context model and running the large prompt:

- Host memory used: ~21 GiB of 124 GiB.
- Docker-reported container RSS: ~157 MiB (Vulkan/unified GPU memory is not
  fully represented in the container cgroup).
- Peak host memory did not materially exceed the model-loaded baseline for this
  run.

Note: decode throughput drops sharply at 30k prompt tokens in this single run.

## 65536 context (`--no-cache-prompt`)

| Target tokens | Prompt tokens | Prompt ms | Prompt tok/s | Decode tok/s (8 tokens) |
| ---: | ---: | ---: | ---: | ---: |
| 55000 | 60205 | 134828.08 | 446.53 | 11.99 |

Memory after loading 65536-context model and running the large prompt:

- Host memory used: ~25 GiB of 124 GiB.
- Docker-reported container RSS: ~185 MiB.
- Prompt throughput dropped from ~705 tok/s at ~30k tokens to ~447 tok/s at ~60k tokens.
- Decode throughput dropped to ~12 tok/s.

## Configuration comparison (8192 context, cold, ~4550 prompt tokens)

| Config | Prompt tok/s | Decode tok/s (8 tokens) | Host mem after load |
| --- | ---: | ---: | ---: |
| Baseline Q4_K_M, f16 KV, b2048/ub512, 16 threads | 1561.54 | 62.56 | ~19 GiB |
| Q4_K_M, q8_0 KV, b2048/ub512, 16 threads | 1391.68 | 25.22 | ~19 GiB |
| Q4_K_M, f16 KV, b4096/ub1024, 16 threads | 1524.34 | 20.92 | ~19 GiB |
| Q4_K_M, f16 KV, b2048/ub512, 8 threads | 1390.59 | 20.88 | ~19 GiB |
| Q4_K_M, f16 KV, b2048/ub512, 32 threads | 1376.39 | 15.53 | not recorded |
| Q8_0 model, f16 KV, b2048/ub512, 16 threads | 1447.44 | 19.41 | ~34 GiB |

Coding quality:

- Baseline Q4_K_M passed `coding_task_1` (`parse_duration`) with hidden tests.

Findings:

- 16 threads is best among tested thread counts.
- A longer 10-token run showed f16 and q8_0 KV decode are close (~25.4 vs ~23.8 tok/s); the earlier 8-token f16 value (62.56) was an outlier/noisy.
- A 256-token decode run is more representative:
  - Q4_K_M, f16 KV: 75.23 tok/s
  - Q8_0, f16 KV: 57.39 tok/s
- Larger batches did not improve this small 4k prefill case.
- `-ub` comparison at 4k (b=4096):
  - ub=1024: 1524.54 prompt tok/s
  - ub=2048: 1540.09 prompt tok/s
  - Difference is small/noisy; 1024 remains a safe default.
- Q8_0 is slower and uses much more memory; Q4_K_M remains the baseline.
- Decode numbers are noisy because they are based on 8 generated tokens.

## Candidate runtimes to evaluate

- **SelfRef/llama.cpp-rdna** (`SelfRef/llama.cpp-rdna`): Strix Halo Vulkan fork with ROCmFPx formats and measured RDNA3 patches. Claimed small gains (about +2.8% prefill at 32k on RDNA3). Env knob: `LLAMA_KV_ROW_PAD=256` (measured null on some cards; leave unset unless tested). Also related `SelfRef/exllamav3-rdna` for single-request EXL3 decoding, but that is a different quant/runtime path.
- **Strix-Halo/strix-llama.cpp**: tuned Vulkan fork for Strix Halo with adaptive speculative decoding (`--spec-draft-adaptive`); claims 1.9x mainline prefill on MoE. Worth testing if speculative decoding is acceptable for one-shot tasks.
- **kyuz0/amd-strix-halo-toolboxes**: prebuilt llama.cpp Vulkan/ROCm containers for gfx1151; useful for backend comparison without building.
- **Nathanw1014/strix-halo-llamacpp**: ready-to-run llama.cpp bundle with FA + MoE prefill fixes, bundled Mesa driver; good for long-context quantized-KV workloads.
- **asf0/libstrix**: vLLM-based Strix Halo stack with custom HIP kernels and optional XDNA2 NPU prefill; claims large prefill/decode gains, but uses its own recipes/quantizations and is not drop-in GGUF/llama.cpp. Env toggles: `STRIX_DISABLE` / `STRIX_ENABLE`.
- **radiance-strix** (`jsaigou/radiance-strix`): Radiance port for Strix Halo; separate engine, not GGUF/llama.cpp-compatible.
- **Lemonade** (`lemonade-sdk/lemonade`): AMD-focused local server that can wrap Strix Halo toolboxes (`nathanw`, `halobox`, `rocmfpx`, etc.) and ROCm/Vulkan/CPU backends. It is a backend manager, not a single tuned engine; useful for comparing Strix Halo toolboxes without manual compose files.
- **Citron**: not identified as a Strix Halo inference runtime in this research. Lemonade is the closest match among the searched servers, not a Citron-specific backend.

Tuning knobs already available in the current llama.cpp Vulkan runtime:

- `-ngl 99`
- `-fa on`
- `-b` / `-ub`
- `-t` / `-tb`
- `-ctk` / `-ctv`
- `LLAMA_KV_ROW_PAD` (fork-specific)
- `--spec-draft-adaptive` (fork-specific)

## Nathanw Strix Halo toolbox (`kyuz0/amd-strix-halo-toolboxes:vulkan-radv-performance`)

8192 context, Q4_K_M:

| Metric | Official Vulkan | Nathanw toolbox |
| --- | ---: | ---: |
| 4k prompt tok/s | 1561.54 | 1440.64 |
| 8-token decode tok/s | 62.56 | 61.37 |
| 256-token decode tok/s | 75.23 | 74.09 |

32768 context, Q4_K_M, 28k prompt:

| Metric | Official Vulkan | Nathanw toolbox |
| --- | ---: | ---: |
| Prompt tok/s | 705.47 | 762.99 |
| 8-token decode tok/s | 16.36 | 36.23 |
| Host mem after load | ~21 GiB | ~22 GiB |

Findings:

- Nathanw is slightly slower at 4k prefill but better at 30k prefill (+8%).
- Its 8-token decode at 30k is much higher, though 256-token decode is essentially tied.
- It is a drop-in GGUF replacement and worth keeping as an alternate runtime.

## ROCm Strix Halo toolbox (`kyuz0/amd-strix-halo-toolboxes:rocm-10.0-strix-llama`)

8192 context, Q4_K_M:

| Metric | Vulkan official | ROCm Strix |
| --- | ---: | ---: |
| 4k prompt tok/s | 1561.54 | 2741.94 |
| 8-token decode tok/s | 62.56 | 60.24 |
| 256-token decode tok/s | 75.23 | 72.88 |

32768 context, Q4_K_M, 28k prompt:

| Metric | Vulkan official | ROCm Strix |
| --- | ---: | ---: |
| Prompt tok/s | 705.47 | 1459.98 |
| 8-token decode tok/s | 16.36 | 35.56 |
| Host mem after load | ~21 GiB | ~22 GiB |

Findings:

- ROCm is dramatically faster for prefill, especially at long context (~2.1x at 30k).
- Decode is essentially tied (72.88 vs 75.23 tok/s at 256 tokens).
- This is the strongest drop-in replacement tested so far.

## ROCm 64k context (`rocm-10.0-strix-llama`)

| Metric | Value |
| --- | ---: |
| Prompt tokens | 60204 |
| Prompt ms | 63023.56 |
| Prompt tok/s | 955.26 |
| 8-token decode tok/s | 24.64 |
| 256-token decode tok/s | 72.75 |
| Host mem after load/run | ~25 GiB |

Findings:

- ROCm still scales well to 60k tokens (~955 tok/s), far above Vulkan at similar size (~447 tok/s).
- Decode remains ~73 tok/s at 256 tokens.

## Host kernel / device configuration (as tested)

- Kernel: `7.3.4+deb13-amd64`
- Boot cmdline: `ro ip=:::::enp193s0:dhcp quiet`
- IOMMU: not explicitly disabled in GRUB (`amd_iommu=off` not set)
- AMDGPU GTT size: not explicitly set (`amdgpu.gttsize` not set)
- Devices present: `/dev/dri`, `/dev/kfd`, `/dev/accel/accel0`
- Current config is the default Debian setup; libstrix-style NPU runs would need `amdgpu.gttsize`, `ttm.pages_limit`, and possibly `iommu.passthrough=1`.

## ROCm knob comparison (8192 context, 4k prompt, Q4_K_M)

| Config | Prompt tok/s | Decode tok/s (8 tokens) |
| --- | ---: | ---: |
| Baseline ROCm, ub512 | 2741.94 | 60.24 |
| ub1024 | 2948.25 | 60.94 |
| ub2048 | 2987.68 | 60.26 |
| q8_0 KV cache | 2698.41 | 56.59 |
| ub2048 + `HSA_ENABLE_SDMA=0` | 3008.67 | 60.54 |

32k prompt (28k tokens):

| Config | Prompt tok/s |
| --- | ---: |
| Baseline ROCm, ub512 | 1459.98 |
| ub2048 + `HSA_ENABLE_SDMA=0` | 1501.54 |

Findings:

- `ub=2048` is the best tested micro-batch size.
- `HSA_ENABLE_SDMA=0` adds a small additional gain.
- q8_0 KV cache is slower on ROCm in this test.
- New baseline uses `ub=2048` and `HSA_ENABLE_SDMA=0`.

## Additional tuning research

Tested on the ROCm Strix toolbox:

- `ROCBLAS_USE_HIPBLASLT=1`: no meaningful improvement on this image; 4k prompt throughput moved from 2741.94 to 2704.46 tok/s and 32k from 1459.98 to 1447.75 tok/s. The toolbox image likely already enables optimized BLAS.
- `--no-mmap`: not supported by this `llama-server` build (`invalid argument`).
- `--no-cache-prompt`: useful for benchmarking cold prefill; not needed for production if prompt caching is desired.

Other known tuning levers not yet tested:

- `HSA_ENABLE_SDMA=0` and related HSA env vars for stability/performance.
- `GPU_MAX_HW_QUEUES` / ROCm queue settings.
- `-ub` larger than 512 on ROCm (only 512/1024 tested on Vulkan).
- `-ctk` / `-ctv` q8_0 on ROCm (Vulkan q8 KV hurt decode; ROCm may differ).
- Flash attention variants and `--flash-attn` settings.
- Speculative decoding (`--spec-draft-adaptive` on Strix-Halo fork).
- Host changes for libstrix: `amdgpu.gttsize`, `ttm.pages_limit`, `amd_iommu=off` / `iommu.passthrough=1`.

Recommended baseline remains ROCm Strix with f16 KV, 16 threads, 2048/512 batches, 8192 context.

## External comparison / what to expect

Observed external Strix Halo results are not directly comparable because they use
different models, quants, context depths, and backends. Useful reference points:

- llama.cpp ROCm tuned reports for Qwen3-Coder-30B-A3B Q4_K_M are in the
  ~843-1440 tok/s range depending on depth and build.
- Our ROCm baseline reaches 3008.67 tok/s at 4k and 1501.54 tok/s at ~30k for
  Qwen3-Coder-30B-A3B Q4_K_M.
- Nathanw toolbox reaches 762.99 tok/s at ~30k in our test.
- libstrix reports much higher numbers for its own models/quantizations
  (e.g. Qwen3.6-35B-A3B FP8 at 2380 tok/s at 64k), but those are different
  models and not drop-in GGUF llama.cpp results.
- Therefore, our ROCm result is already near the top of comparable
  llama.cpp/Qwen3-Coder reports; libstrix may offer a larger jump but requires
  host/kernel and model-recipe changes.

## Kernel-parameter change test

Applied GRUB parameters:

- `amdgpu.gttsize=120000`
- `ttm.pages_limit=30720000`
- `amd_iommu=off`

Results with ROCm baseline:

| Config | 4k prompt tok/s | 32k prompt tok/s |
| --- | ---: | ---: |
| Before kernel change | 3008.67 | 1501.54 |
| After kernel change | 3037.42 | 1487.80 |

Observation:

- Slight improvement at 4k, slight regression at 32k.
- ROCm now warns: `Flash Attention over K/V rows is assigned to device CPU (usually due to missing support)` and disables that fused path.
- Overall performance is similar, but the FA warning is a caution. If long-context FA matters, consider testing `iommu.passthrough=1` instead of `amd_iommu=off`, or revert IOMMU change.

## libstrix test attempt

- libstrix is a separate vLLM-based Strix Halo stack, not drop-in GGUF/llama.cpp.
- It does not provide a Qwen3-Coder-30B-A3B recipe in the tested checkout; supported models include Qwen3.6, Qwen3.8, Qwen4, Gemma, LFM, etc.
- Attempted `qwen4-35b-a3b` with Qwen/Qwen4-35B-A3B.
- The container loaded the model but the API server did not become ready within the test window; the memory guard also triggered until `STRIX_MIN_AVAIL_GB` was lowered.
- libstrix documents much higher throughput for its own models (e.g. Qwen3.6-35B-A3B FP8 at 2380 tok/s at 64k), but this is not a direct comparison to our Qwen3-Coder GGUF baseline.
- For our current goal (fast prefill for one-shot coding tasks with Qwen3-Coder), the ROCm llama.cpp baseline remains the practical choice.

## Notes

- Prompt cache was defeated by adding a unique run ID to each benchmark prompt.
- Decode numbers are based on only 8 generated tokens, so treat them as indicative.
- Baseline config remains Q4_K_M with f16 KV cache, 16 threads, and 2048/512 batches.
- Quantization comparison for Q8_0 is recorded above; BF16 and dynamic quants remain optional.
