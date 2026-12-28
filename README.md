---
license: apache-2.0
base_model: Qwen/Qwen3.5-35B-A3B
base_model_relation: adapter
pipeline_tag: text-generation
language:
- id
- en
tags:
- gguf
- lora
- qwen3.5
- moe
- coding
- experimental
---

# Akalira-0.1-Hydro

Akalira Hydro is an experimental Indonesian-oriented, general-purpose chat and coding LoRA adapter for a quantized 35B mixture-of-experts model. Developed for the Akalira AI project ([akalira.com](https://akalira.com)).

## Model details

| Property | Value |
|---|---|
| Base model | [Qwen3.5-35B-A3B](https://huggingface.co/Qwen/Qwen3.5-35B-A3B) |
| Quantized base | [bartowski/Qwen_Qwen3.5-35B-A3B-GGUF](https://huggingface.co/bartowski/Qwen_Qwen3.5-35B-A3B-GGUF), Q4_K_M |
| Parameters | Approximately 35B total, 3B active per token (base model) |
| Adapter format | GGUF LoRA; 1,720,320 FP32 parameters (80 tensors), 6.57 MiB |
| Training | CPU-only QVAC Fabric, rank 8, alpha 16, 512-token sequences |
| Dataset | 51 original synthetic conversations, 3 reserved for trainer validation |
| Final run | 47 saved optimizer checkpoints, 48/48 reported data positions; ~15h38m |
| Training/validation loss | 2.38470 / 1.07558 |
| Evaluated context | 4,096 tokens |
| Extended context | 400,128 tokens successfully allocated at startup using YaRN; long-input quality not validated |

This repository distributes the **adapter**, not full or merged 35B weights. Download the exact compatible quantized base separately. The training procedure does not rewrite every base parameter and does not establish improved general intelligence.

## Quick start (Linux, CPU)

Build the tested [QVAC Fabric](https://github.com/tetherto/qvac-fabric) revision, with a C++ toolchain, CMake, Git, curl, and Python 3:

```bash
git clone https://github.com/tetherto/qvac-fabric.git
cd qvac-fabric
git checkout 6b83d2277393ac288dedeaabbef0d143a05cffbf
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DLLAMA_BUILD_SERVER=ON -DLLAMA_BUILD_UI=OFF -DLLAMA_BUILD_TESTS=OFF -DGGML_CUDA=OFF -DGGML_VULKAN=OFF -DLLAMA_CURL=OFF
cmake --build build --target llama-server -j 2
cd ..
curl -fL --retry 3 -C - -o Qwen3.5-35B-A3B-Q4_K_M.gguf 'https://huggingface.co/bartowski/Qwen_Qwen3.5-35B-A3B-GGUF/resolve/main/Qwen_Qwen3.5-35B-A3B-Q4_K_M.gguf'
echo '2f2df1e8b2e92b642c1850ea1734b341cc8ca5098c42cc0a8b8c436a8d4751ab  Qwen3.5-35B-A3B-Q4_K_M.gguf' | sha256sum -c -
```

Keep the downloaded adapter in the same working directory. Its SHA-256 is `7dc5d866093b5eee7867077a9ca82ebfd399ecb57d72938911a5856970ed0320`. Run:

```bash
./qvac-fabric/build/bin/llama-server \
  -m Qwen3.5-35B-A3B-Q4_K_M.gguf \
  --lora akalira-0.1-hydro-adapter.gguf \
  --alias akalira-0.1-hydro --host 127.0.0.1 --port 8084 \
  -ngl 0 -t 2 -tb 2 -c 4096 -np 1 --reasoning off
```

This example binds only to localhost. Protect any network-facing API with authentication and TLS. On our test VPS, 48 GB RAM and two vCPUs were sufficient. For the extended-context experiment, use `-c 400000 -b 256 -ub 64 -fa auto --rope-scaling yarn --rope-scale 2 --yarn-orig-ctx 262144` instead of `-c 4096`; allocation alone is not a long-context accuracy or latency benchmark. Static YaRN may reduce short-context quality. With two vCPUs, very long prompts can take hours.

## Evaluation

Paired internal holdout of 12 prompts (Python, JavaScript, SQL, debugging, math, networking, architecture, security and evaluation planning), same temperature 0, seed 42, hardware and runtime. Adapter scale 0 versus 1. Second run used a shared concise-response instruction and maximum 1,536 generation tokens. No output truncation for Hydro.

| Metric | Base | Hydro |
|---|---:|---:|
| Fully met all rubric criteria (manual review) | 6/12 | 6/12 |
| Independent Python function tests | 18/18 | 18/18 |
| Natural stop | 11/12 | 12/12 |
| Generated tokens | 5,133 | 4,807 |
| Generation speed | 5.60 tok/s | 5.59 tok/s |
| End-to-end response time, 12 prompts | 1,012.33 s | 956.64 s |

Results are **small internal tests**, not a standardized public benchmark. The adapter retained basic coding performance in this test and produced shorter responses. It did not demonstrate a general quality or decoding-speed improvement over the base model. Both models require improvement on database idempotency, safe auth troubleshooting, secure architecture, and security; do not rely on them for high-stakes decisions or run generated code without review. Raw results and the held-out prompts are included for reproducibility.

## Training

See the training scripts and dataset in `training/`. The supplied preparation and smoke-test scripts were designed for a dedicated Ubuntu lab VPS; inspect them before running because they install build dependencies and use `/opt/akalira-hydro`. The benchmark prompts are separate from the training set. No private customer data was used.

## License and attribution

The Akalira adapter and original synthetic training materials are released under Apache-2.0. The base model is Qwen3.5-35B-A3B, released by Qwen under Apache-2.0; the Q4_K_M quantization is by bartowski. Credits to Qwen, bartowski, QVAC Fabric and llama.cpp. The base weights and runtime source are not included in this repository; obtain them from their respective upstream repositories and retain their license notices.
