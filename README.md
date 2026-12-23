# Awesome Open-Source AI Tools

149 AI tools that at least three different Reddit users recommended to someone else, in at least three separate threads. Launch posts and self-promotion are not counted.

[Browse and filter on the web](https://www.veilo.dev/resources/open-source-ai-tools) · [New finds on X → @yanqingbuilds](https://www.veilo.dev/go/x?from=repo)

_149 tools · data from 2026-10-23 to 2026-12-17 · repository facts checked 2026-12-23_

- [Hidden gems](#hidden-gems) (47)
- [Local inference and GPU acceleration](#local-inference-and-gpu-acceleration) (56)
- [Coding agents, skills and plugins](#coding-agents-skills-and-plugins) (52)
- [Image, video and audio generation](#image-video-and-audio-generation) (35)
- [Evaluation, prompts and utilities](#evaluation-prompts-and-utilities) (6)
- [How a tool gets listed](#how-a-tool-gets-listed)

## Hidden gems

Under 1,000 stars, yet at least three people recommended each one.

| Tool | What it does | Recommended by | Stars | Last push | Licence |
|---|---|--:|--:|---|---|
| [stew675/llama-cpp-rdna-boosts](https://github.com/stew675/llama-cpp-rdna-boosts) | A patch series for llama.cpp that adds AMD RDNA-specific performance optimizations to local model inference. | 16 people, 2 communities | 629 | 2026-12-23 | MIT |
| [chanon/comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline) | ComfyUI workflow and timeline nodes for generating, extending, prepending, bridging, editing and looping MiniMax H3 videos. | 14 people, 3 communities | 351 | 2026-10-23 | GPL-3.0 |
| [RaymondHuang210129/llama.cpp-adaptive-kv-streaming](https://github.com/RaymondHuang210129/llama.cpp-adaptive-kv-streaming) | A llama.cpp fork that keeps full KV cache in system RAM and streams needed portions into VRAM through a ring buffer. | 14 people, 4 communities | 512 | 2026-12-21 | MIT |
| [iamwavecut/ninfer-all](https://github.com/iamwavecut/ninfer-all) | A C++/CUDA inference engine that runs language models on NVIDIA GPUs and serves OpenAI, Anthropic and llama.cpp APIs. | 11 people, 3 communities | 665 | 2026-12-23 | Apache-2.0 |
| [nixcat-dev/adamant](https://github.com/nixcat-dev/adamant) | Runs the Qwen3.8-Flash-Next MoE model on RTX 40/30-series GPUs, spilling experts to system RAM, via OpenAI- and Anthropic-compatible APIs. | 9 people, 2 communities | 197 | 2026-11-11 | MIT |
| [JakeATX/llamAmpere](https://github.com/JakeATX/llamAmpere) | A llama.cpp fork tuned for NVIDIA RTX 30-series GPUs, with custom CUDA kernels and a 4-bit KV cache. | 8 people, 2 communities | 668 | 2026-12-23 | MIT |
| [freriadoc/Avalon](https://github.com/freriadoc/Avalon) | A llama.cpp fork that runs Qwen MoE models on one consumer GPU, keeping experts in system RAM. | 8 people, 3 communities | 675 | 2026-12-23 | MIT |
| [FahadAlAlawi/Basalt-RTX40](https://github.com/FahadAlAlawi/Basalt-RTX40) | Runs local LLMs on NVIDIA RTX 40-Series GPUs, serving OpenAI-compatible and Anthropic-compatible APIs. | 7 people, 2 communities | 216 | 2026-12-23 | MIT |
| [nicejunjie/Strata-rdna3](https://github.com/nicejunjie/Strata-rdna3) | A fork of the Strata inference engine tuned to run Qwen models on one or two AMD RDNA3 GPUs. | 7 people, 2 communities | 220 | 2026-12-22 | MIT |
| [beamivalice/sushi](https://github.com/beamivalice/sushi) | Local AI server that runs low-bit STQ and EXL3-Affine quantized models on Apple Silicon using a Metal engine. | 7 people, 4 communities | 750 | 2026-12-23 | Custom licence |
| [Indras-Mirror/Xolotl](https://github.com/Indras-Mirror/Xolotl) | Runs large mixture-of-experts models on one PC, tiering experts across VRAM, RAM and NVMe, with OpenAI- and Anthropic-compatible APIs. | 7 people, 3 communities | 637 | 2026-12-23 | MIT |
| [achyudh/llama.cpp](https://github.com/achyudh/llama.cpp) | A llama.cpp fork adding KV cache streaming between host RAM and GPU VRAM, plus ROCm optimizations for AMD RDNA 4. | 6 people, 2 communities | 110 | 2026-12-22 | MIT |
| [KurrynDev13/Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada) | Runs supported language models locally on NVIDIA RTX 40-series GPUs, serving OpenAI and Anthropic compatible APIs. | 6 people, 2 communities | 702 | 2026-12-22 | MIT |
| [jpezzulli/pennyroyal](https://github.com/jpezzulli/pennyroyal) | Runs Qwen3.8 Flash-Next NVFP4 on one RTX PRO 6000 Blackwell using SGLang, with persistent conversation caching. | 6 people, 2 communities | 231 | 2026-12-22 | Apache-2.0 |
| [shootthesound/ComfyUI-Fizgig-H3-Still](https://github.com/shootthesound/ComfyUI-Fizgig-H3-Still) | Two ComfyUI nodes that make MiniMax H3 generate and decode true single-frame still images. | 5 people, 2 communities | 196 | 2026-09-26 | MIT |
| [MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks) | Serves DeepSeek-V4.1-Flash on two DGX Sparks through OpenAI-compatible and Anthropic Messages APIs using patched TensorFold. | 5 people, 2 communities | 771 | 2026-12-20 | Apache-2.0 |
| [roycho87/geiru_context_suite](https://github.com/roycho87/geiru_context_suite) | ComfyUI nodes for long MiniMax H3 videos that reduce quality drift across chained clips or overlapping render windows. | 5 people, 2 communities | 253 | 2026-12-23 | GPL-3.0 |
| [roadmaus/ComfyUI-Continuity](https://github.com/roadmaus/ComfyUI-Continuity) | A ComfyUI node that generates AI video and stills from prompts and attached media, with multi-shot timelines and local open-weight models. | 5 people, 2 communities | 173 | 2026-12-22 | MIT |
| [shootthesound/Fizgig](https://github.com/shootthesound/Fizgig) | Trains, fine-tunes, repairs and extracts LoRAs for image, video and music generation models. | 5 people, 1 community | 911 | 2026-12-23 | Apache-2.0 |
| [alesha-pro/maya-inkling-mini](https://github.com/alesha-pro/maya-inkling-mini) | An inference engine that runs the Inkling 2 Mini model on local GPUs, serving OpenAI and Anthropic compatible APIs. | 5 people, 2 communities | 236 | 2026-11-29 | MIT |
| [paperniuk/splash](https://github.com/paperniuk/splash) | Unofficial port of Inco's Splash inference engine that serves local models to agents and API clients on M1/M2 Macs. | 5 people, 2 communities | 561 | 2026-12-23 | Apache-2.0 |
| [lastreload/mnemonic-proxy](https://github.com/lastreload/mnemonic-proxy) | A proxy between coding agent and model server that moves old tool outputs into a SQLite archive, recallable on demand. | 4 people, 3 communities | 100 | 2026-12-22 | MIT |
| [DevDock-AI/Speedy](https://github.com/DevDock-AI/Speedy) | Runs open-weight LLMs on NVIDIA gaming GPUs or Apple Silicon Macs, serving OpenAI and Anthropic compatible APIs to coding agents. | 4 people, 3 communities | 170 | 2026-12-15 | Custom licence |
| [duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) | Turns a short description and optional references into an editable prompt for MiniMax H3 video and image workflows. | 4 people, 2 communities | 351 | 2026-12-22 | MIT |
| [dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere) | Local LLM inference engine for NVIDIA Ampere and Ada GPUs, offloading overflow MoE experts to system RAM. | 4 people, 2 communities | 205 | 2026-12-23 | MIT |
| [ValerioDolci/capy-flash](https://github.com/ValerioDolci/capy-flash) | Inference server running six models on one or two 16 GB GPUs, with OpenAI- and Anthropic-compatible HTTP APIs. | 4 people, 3 communities | 213 | 2026-12-22 | Apache-2.0 |
| [bpx03/QEngine](https://github.com/bpx03/QEngine) | Inference server running specific large language models on NVIDIA RTX GPUs, with OpenAI and Anthropic compatible APIs. | 4 people, 2 communities | 282 | 2026-12-22 | MIT |
| [bsaleh03/ASCII-Condensed-prune-tools](https://github.com/bsaleh03/ASCII-Condensed-prune-tools) | Prunes unused vocabulary tokens from byte-level BPE GGUF models to shrink their embedding and output tensors. | 4 people, 2 communities | 77 | 2026-09-05 | No licence stated |
| [christopherowen/spark-ds41f](https://github.com/christopherowen/spark-ds41f) | Deploys, tunes and benchmarks DeepSeek V4.1 Flash with Docker and vLLM across one to eight DGX Sparks. | 4 people, 4 communities | 472 | 2026-12-23 | Apache-2.0 |
| [komikndr/raylight](https://github.com/komikndr/raylight) | ComfyUI multi-GPU nodes that split image or video sequences and model weights across GPUs using Ray. | 4 people, 3 communities | 502 | 2026-12-20 | Apache-2.0 |
| [patch-gg/anymove](https://github.com/patch-gg/anymove) | Turns an AI-generated two-view video into a GLB animation for a rigged creature by tracking its joints in 3D. | 4 people, 2 communities | 826 | 2026-11-13 | Apache-2.0 |
| [Zironic/H3-Optimizations](https://github.com/Zironic/H3-Optimizations) | ComfyUI nodes for MiniMax H3 that reduce peak VRAM use and optionally speed up generation with sparse attention. | 3 people, 2 communities | 207 | 2026-11-17 | No licence stated |
| [aikitoria/open-gpu-kernel-modules](https://github.com/aikitoria/open-gpu-kernel-modules) | Patched NVIDIA Linux kernel modules enabling GPU-to-GPU transfers over PCIe BAR1 or NVLink on RTX 30, 40 and 50 series. | 3 people, 2 communities | 803 | 2026-12-05 | Custom licence |
| [enwove/flyx](https://github.com/enwove/flyx) | Local LLM engine that runs GGUF models on NVIDIA GPUs and serves them over OpenAI- and Anthropic-compatible APIs. | 3 people, 2 communities | 407 | 2026-12-23 | Apache-2.0 |
| [ethanfel/ComfyUI-MiniMaxH3-Context-Loop](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Context-Loop) | ComfyUI nodes that build multi-scene MiniMax H3 videos, with per-scene review, retry, checkpointing, resume and final assembly. | 3 people, 2 communities | 598 | 2026-10-14 | GPL-3.0 |
| [Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder](https://github.com/Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder) | ComfyUI nodes for writing structured MiniMax H3 video prompts and managing reference media and RefMods. | 3 people, 1 community | 365 | 2026-10-17 | MIT |
| [jplenio/Plenio-Music-Production-System](https://github.com/jplenio/Plenio-Music-Production-System) | A ComfyUI suite that turns a text idea into a song with lyrics, editable score, cover art and mastering. | 3 people, 2 communities | 185 | 2026-12-22 | Apache-2.0 |
| [Mozer/ComfyUI-PixelDriftFix](https://github.com/Mozer/ComfyUI-PixelDriftFix) | ComfyUI custom node that realigns edited or upscaled images to the source image to correct pixel drift, stretching and cropping. | 3 people, 1 community | 75 | 2026-11-08 | No licence stated |
| [Carasibana/ComfyUI-H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | ComfyUI nodes that track small faces in MiniMax H3 video, regenerate the face crops with H3, and composite them back. | 3 people, 2 communities | 700 | 2026-12-18 | MIT |
| [davide-troiani/moeshift](https://github.com/davide-troiani/moeshift) | Runs Mixture-of-Experts language models on Apple Silicon by streaming experts from SSD on demand. | 3 people, 3 communities | 220 | 2026-12-19 | MIT |
| [facok/comfyui-krea2-controlnet](https://github.com/facok/comfyui-krea2-controlnet) | ComfyUI nodes that run Krea2 Control LoRA inference by injecting a VAE-encoded control image latent during sampling. | 3 people, 2 communities | 276 | 2026-07-04 | No licence stated |
| [gpillon/ignis](https://github.com/gpillon/ignis) | Single-GPU inference engine that serves Qwen text and image models on NVIDIA RTX cards through an OpenAI-compatible API. | 3 people, 2 communities | 85 | 2026-12-23 | Apache-2.0 |
| [jmnargi/Strata-V100](https://github.com/jmnargi/Strata-V100) | A fork of Strata that runs Qwen3.8-Flash-Next locally, keeping NVIDIA Tesla V100 (sm_70) support working. | 3 people, 1 community | 217 | 2026-12-18 | MIT |
| [lumenastrum/clio-style-preview](https://github.com/lumenastrum/clio-style-preview) | A ComfyUI custom node that adds one of 414 art-style text prompts to your prompt, with thumbnail previews. | 3 people, 1 community | 212 | 2026-11-30 | Custom licence |
| [StanLukuvka/ComfyUI-SPEED-Sampler](https://github.com/StanLukuvka/ComfyUI-SPEED-Sampler) | ComfyUI sampler nodes that start denoising at low resolution and increase it progressively to speed up video and image generation. | 3 people, 1 community | 132 | 2026-11-20 | Custom licence |
| [vadympetryshyn/effort-pilot](https://github.com/vadympetryshyn/effort-pilot) | A Claude Code plugin that automatically sets the reasoning effort for each turn based on what the message asks. | 3 people, 1 community | 11 | 2026-12-23 | MIT |
| [zellige-ai/basinkv](https://github.com/zellige-ai/basinkv) | Offloads LLM KV cache to host RAM and NVMe for llama.cpp, SGLang, and vLLM, keeping a fixed GPU working set. | 3 people, 1 community | 244 | 2026-12-21 | Custom licence |

## Local inference and GPU acceleration

Run, quantize or speed up models on your own hardware.

| Tool | What it does | Recommended by | Stars | Last push | Licence |
|---|---|--:|--:|---|---|
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | Runs large AI models locally through a desktop or terminal app, overflowing to RAM or SSD, with OpenAI- and Anthropic-compatible APIs. | 89 people, 14 communities | 67,988 | 2026-12-23 | MIT |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | Local LLM inference engine for NVIDIA Blackwell GPUs that keeps overflow mixture-of-experts weights in system RAM. | 33 people, 4 communities | 9,452 | 2026-12-23 | MIT |
| [simplexai-labs/PolyStrata](https://github.com/simplexai-labs/PolyStrata) | Runs large mixture-of-experts AI models locally on a PC, for chat, coding, apps and coding agents. | 30 people, 8 communities | 3,065 | 2026-12-23 | MIT |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | A C/C++ engine that runs LLM and multimodal model inference locally or in the cloud, with an OpenAI-compatible server. | 20 people, 5 communities | 140,295 | 2026-12-23 | MIT |
| [mw00/project-maya](https://github.com/mw00/project-maya) | Runs large mixture-of-experts models locally by spreading experts across GPU, RAM and SSD, with OpenAI- and Anthropic-compatible APIs. | 17 people, 2 communities | 4,414 | 2026-12-23 | MIT |
| [stew675/llama-cpp-rdna-boosts](https://github.com/stew675/llama-cpp-rdna-boosts) | A patch series for llama.cpp that adds AMD RDNA-specific performance optimizations to local model inference. | 16 people, 2 communities | 629 | 2026-12-23 | MIT |
| [RaymondHuang210129/llama.cpp-adaptive-kv-streaming](https://github.com/RaymondHuang210129/llama.cpp-adaptive-kv-streaming) | A llama.cpp fork that keeps full KV cache in system RAM and streams needed portions into VRAM through a ring buffer. | 14 people, 4 communities | 512 | 2026-12-21 | MIT |
| [incoai/splash](https://github.com/incoai/splash) | Local inference engine for Apple silicon that serves coding agents and OpenAI- or Anthropic-compatible applications on one Mac. | 13 people, 10 communities | 4,770 | 2026-12-23 | Apache-2.0 |
| [iamwavecut/ninfer-all](https://github.com/iamwavecut/ninfer-all) | A C++/CUDA inference engine that runs language models on NVIDIA GPUs and serves OpenAI, Anthropic and llama.cpp APIs. | 11 people, 3 communities | 665 | 2026-12-23 | Apache-2.0 |
| [Helldez/BigMoeOnEdge](https://github.com/Helldez/BigMoeOnEdge) | Runs Mixture-of-Experts models larger than device memory by streaming experts from flash storage, built on llama.cpp. | 10 people, 4 communities | 1,708 | 2026-12-22 | Apache-2.0 |
| [syv-ai/HyperQwen](https://github.com/syv-ai/HyperQwen) | Serves Qwen models on consumer NVIDIA GPUs through patched vLLM and converted checkpoints, behind an OpenAI-compatible API. | 9 people, 4 communities | 2,901 | 2026-12-14 | Apache-2.0 |
| [nixcat-dev/adamant](https://github.com/nixcat-dev/adamant) | Runs the Qwen3.8-Flash-Next MoE model on RTX 40/30-series GPUs, spilling experts to system RAM, via OpenAI- and Anthropic-compatible APIs. | 9 people, 2 communities | 197 | 2026-11-11 | MIT |
| [noonghunna/club-3090](https://github.com/noonghunna/club-3090) | Provides Docker Compose configs, patches and measured results for serving LLMs locally on RTX 3090s and other NVIDIA GPUs. | 9 people, 2 communities | 2,560 | 2026-12-23 | Apache-2.0 |
| [JakeATX/llamAmpere](https://github.com/JakeATX/llamAmpere) | A llama.cpp fork tuned for NVIDIA RTX 30-series GPUs, with custom CUDA kernels and a 4-bit KV cache. | 8 people, 2 communities | 668 | 2026-12-23 | MIT |
| [freriadoc/Avalon](https://github.com/freriadoc/Avalon) | A llama.cpp fork that runs Qwen MoE models on one consumer GPU, keeping experts in system RAM. | 8 people, 3 communities | 675 | 2026-12-23 | MIT |
| [FahadAlAlawi/Basalt-RTX40](https://github.com/FahadAlAlawi/Basalt-RTX40) | Runs local LLMs on NVIDIA RTX 40-Series GPUs, serving OpenAI-compatible and Anthropic-compatible APIs. | 7 people, 2 communities | 216 | 2026-12-23 | MIT |
| [nicejunjie/Strata-rdna3](https://github.com/nicejunjie/Strata-rdna3) | A fork of the Strata inference engine tuned to run Qwen models on one or two AMD RDNA3 GPUs. | 7 people, 2 communities | 220 | 2026-12-22 | MIT |
| [0xShug0/audio.cpp](https://github.com/0xShug0/audio.cpp) | A C++ inference framework built on ggml that runs audio models locally, including speech synthesis, recognition and music generation. | 7 people, 4 communities | 4,966 | 2026-12-23 | Custom licence |
| [beamivalice/sushi](https://github.com/beamivalice/sushi) | Local AI server that runs low-bit STQ and EXL3-Affine quantized models on Apple Silicon using a Metal engine. | 7 people, 4 communities | 750 | 2026-12-23 | Custom licence |
| [Indras-Mirror/Xolotl](https://github.com/Indras-Mirror/Xolotl) | Runs large mixture-of-experts models on one PC, tiering experts across VRAM, RAM and NVMe, with OpenAI- and Anthropic-compatible APIs. | 7 people, 3 communities | 637 | 2026-12-23 | MIT |
| [achyudh/llama.cpp](https://github.com/achyudh/llama.cpp) | A llama.cpp fork adding KV cache streaming between host RAM and GPU VRAM, plus ROCm optimizations for AMD RDNA 4. | 6 people, 2 communities | 110 | 2026-12-22 | MIT |
| [KurrynDev13/Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada) | Runs supported language models locally on NVIDIA RTX 40-series GPUs, serving OpenAI and Anthropic compatible APIs. | 6 people, 2 communities | 702 | 2026-12-22 | MIT |
| [nace-ai/kapitsa](https://github.com/nace-ai/kapitsa) | An inference engine for Apple silicon that runs local models for coding agents and serves OpenAI and Anthropic APIs. | 6 people, 3 communities | 1,061 | 2026-12-22 | Apache-2.0 |
| [jpezzulli/pennyroyal](https://github.com/jpezzulli/pennyroyal) | Runs Qwen3.8 Flash-Next NVFP4 on one RTX PRO 6000 Blackwell using SGLang, with persistent conversation caching. | 6 people, 2 communities | 231 | 2026-12-22 | Apache-2.0 |
| [MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks](https://github.com/MiaAI-Lab/DeepSeek-V4.1-Flash-1214-2x-DGX-Sparks) | Serves DeepSeek-V4.1-Flash on two DGX Sparks through OpenAI-compatible and Anthropic Messages APIs using patched TensorFold. | 5 people, 2 communities | 771 | 2026-12-20 | Apache-2.0 |
| [peonist-ai/halogen-flash-server](https://github.com/peonist-ai/halogen-flash-server) | Inference server running Qwen models on AMD Strix Halo, exposing OpenAI and Anthropic compatible APIs. | 5 people, 3 communities | 1,676 | 2026-12-23 | Custom licence |
| [gufo-org/gufo](https://github.com/gufo-org/gufo) | Inference engine for AMD Ryzen AI machines, serving language, speech, image, video and music models over OpenAI-compatible APIs. | 5 people, 2 communities | 1,734 | 2026-12-23 | MIT |
| [local-inference-lab/rtx6kpro](https://github.com/local-inference-lab/rtx6kpro) | A wiki of Docker builds, vLLM and SGLang runbooks and benchmark tables for running large LLMs on RTX PRO 6000 GPUs. | 5 people, 2 communities | 1,262 | 2026-12-22 | No licence stated |
| [shootthesound/Fizgig](https://github.com/shootthesound/Fizgig) | Trains, fine-tunes, repairs and extracts LoRAs for image, video and music generation models. | 5 people, 1 community | 911 | 2026-12-23 | Apache-2.0 |
| [alesha-pro/maya-inkling-mini](https://github.com/alesha-pro/maya-inkling-mini) | An inference engine that runs the Inkling 2 Mini model on local GPUs, serving OpenAI and Anthropic compatible APIs. | 5 people, 2 communities | 236 | 2026-11-29 | MIT |
| [paperniuk/splash](https://github.com/paperniuk/splash) | Unofficial port of Inco's Splash inference engine that serves local models to agents and API clients on M1/M2 Macs. | 5 people, 2 communities | 561 | 2026-12-23 | Apache-2.0 |
| [DevDock-AI/Speedy](https://github.com/DevDock-AI/Speedy) | Runs open-weight LLMs on NVIDIA gaming GPUs or Apple Silicon Macs, serving OpenAI and Anthropic compatible APIs to coding agents. | 4 people, 3 communities | 170 | 2026-12-15 | Custom licence |
| [dunkman/Basalt-Ampere](https://github.com/dunkman/Basalt-Ampere) | Local LLM inference engine for NVIDIA Ampere and Ada GPUs, offloading overflow MoE experts to system RAM. | 4 people, 2 communities | 205 | 2026-12-23 | MIT |
| [ValerioDolci/capy-flash](https://github.com/ValerioDolci/capy-flash) | Inference server running six models on one or two 16 GB GPUs, with OpenAI- and Anthropic-compatible HTTP APIs. | 4 people, 3 communities | 213 | 2026-12-22 | Apache-2.0 |
| [bpx03/QEngine](https://github.com/bpx03/QEngine) | Inference server running specific large language models on NVIDIA RTX GPUs, with OpenAI and Anthropic compatible APIs. | 4 people, 2 communities | 282 | 2026-12-22 | MIT |
| [RustingStudio/RustingStrata](https://github.com/RustingStudio/RustingStrata) | A pure-Rust inference engine for GGUF models that runs MoE experts exceeding VRAM on the CPU alongside the GPU. | 4 people, 2 communities | 1,198 | 2026-12-22 | Custom licence |
| [bsaleh03/ASCII-Condensed-prune-tools](https://github.com/bsaleh03/ASCII-Condensed-prune-tools) | Prunes unused vocabulary tokens from byte-level BPE GGUF models to shrink their embedding and output tensors. | 4 people, 2 communities | 77 | 2026-09-05 | No licence stated |
| [christopherowen/spark-ds41f](https://github.com/christopherowen/spark-ds41f) | Deploys, tunes and benchmarks DeepSeek V4.1 Flash with Docker and vLLM across one to eight DGX Sparks. | 4 people, 4 communities | 472 | 2026-12-23 | Apache-2.0 |
| [cjpais/Handy](https://github.com/cjpais/Handy) | Desktop app that transcribes speech locally with Whisper or Parakeet models and pastes text into any text field. | 4 people, 4 communities | 43,558 | 2026-12-22 | MIT |
| [datalab-to/marker](https://github.com/datalab-to/marker) | Converts PDFs, images and office documents to Markdown, JSON, chunks or HTML using local layout and OCR models. | 4 people, 4 communities | 41,317 | 2026-12-17 | Apache-2.0 |
| [LostRuins/koboldcpp](https://github.com/LostRuins/koboldcpp) | Runs GGUF language models locally with a built-in web UI, plus image, video, speech and music generation. | 4 people, 4 communities | 12,601 | 2026-12-22 | AGPL-3.0 |
| [Neroued/ninfer](https://github.com/Neroued/ninfer) | Native C++/CUDA inference engine for selected models on RTX 5090 and DGX Spark, with CLI and OpenAI/Anthropic-compatible APIs. | 4 people, 3 communities | 3,696 | 2026-12-21 | Apache-2.0 |
| [aikitoria/open-gpu-kernel-modules](https://github.com/aikitoria/open-gpu-kernel-modules) | Patched NVIDIA Linux kernel modules enabling GPU-to-GPU transfers over PCIe BAR1 or NVLink on RTX 30, 40 and 50 series. | 3 people, 2 communities | 803 | 2026-12-05 | Custom licence |
| [antirez/ds4](https://github.com/antirez/ds4) | Native inference engine that runs selected large language models on Metal, CUDA and ROCm, with an HTTP server and coding agent. | 3 people, 3 communities | 25,239 | 2026-12-19 | MIT |
| [enwove/flyx](https://github.com/enwove/flyx) | Local LLM engine that runs GGUF models on NVIDIA GPUs and serves them over OpenAI- and Anthropic-compatible APIs. | 3 people, 2 communities | 407 | 2026-12-23 | Apache-2.0 |
| [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | OCR model that parses multi-page documents in one request, with inference through Transformers or SGLang. | 3 people, 3 communities | 33,804 | 2026-12-16 | MIT |
| [davide-troiani/moeshift](https://github.com/davide-troiani/moeshift) | Runs Mixture-of-Experts language models on Apple Silicon by streaming experts from SSD on demand. | 3 people, 3 communities | 220 | 2026-12-19 | MIT |
| [gpillon/ignis](https://github.com/gpillon/ignis) | Single-GPU inference engine that serves Qwen text and image models on NVIDIA RTX cards through an OpenAI-compatible API. | 3 people, 2 communities | 85 | 2026-12-23 | Apache-2.0 |
| [ikawrakow/ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) | A llama.cpp fork for running GGUF models on CPU and CUDA GPUs, with additional quantization types. | 3 people, 1 community | 3,639 | 2026-12-22 | MIT |
| [jmnargi/Strata-V100](https://github.com/jmnargi/Strata-V100) | A fork of Strata that runs Qwen3.8-Flash-Next locally, keeping NVIDIA Tesla V100 (sm_70) support working. | 3 people, 1 community | 217 | 2026-12-18 | MIT |
| [lyogavin/airllm](https://github.com/lyogavin/airllm) | Runs and trains large language models on small-VRAM GPUs by streaming model layers from disk. | 3 people, 2 communities | 44,572 | 2026-12-22 | Apache-2.0 |
| [NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference) | A local inference server for selected models on NVIDIA SM103/SM120/SM121 GPUs, with a Rust serving runtime. | 3 people, 2 communities | 1,079 | 2026-12-23 | Apache-2.0 |
| [thewh1teagle/vibe](https://github.com/thewh1teagle/vibe) | Desktop app that transcribes audio and video on your own device using Whisper, Nemotron or Parakeet models. | 3 people, 3 communities | 8,519 | 2026-12-01 | MIT |
| [turboderp-org/exllamav3](https://github.com/turboderp-org/exllamav3) | Inference library that runs and quantizes LLMs locally on NVIDIA and AMD consumer GPUs, with parallel inference. | 3 people, 1 community | 2,039 | 2026-12-23 | MIT |
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Desktop app, web UI and code library for running and fine-tuning LLMs, diffusion and audio models locally. | 3 people, 2 communities | 84,975 | 2026-12-23 | Apache-2.0 |
| [zellige-ai/basinkv](https://github.com/zellige-ai/basinkv) | Offloads LLM KV cache to host RAM and NVMe for llama.cpp, SGLang, and vLLM, keeping a fixed GPU working set. | 3 people, 1 community | 244 | 2026-12-21 | Custom licence |

## Coding agents, skills and plugins

Agents that write code, and the skills, plugins and memory that extend them.

| Tool | What it does | Recommended by | Stars | Last push | Licence |
|---|---|--:|--:|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | A set of composable agent skills for coding agents, covering requirements interviews, specs, tickets, test-driven development, debugging and architecture review. | 32 people, 17 communities | 355,583 | 2026-12-21 | MIT |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | A prompt skill and plugin that directs AI coding agents to reuse existing code and write only what the task needs. | 17 people, 9 communities | 218,425 | 2026-12-14 | MIT |
| [obra/superpowers](https://github.com/obra/superpowers) | A set of composable skills and instructions that guide coding agents through design, planning, test-driven development and code review. | 14 people, 9 communities | 342,464 | 2026-12-18 | MIT |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | A coding assistant skill that shapes replies to lead with the next action, number steps and drop closing filler. | 13 people, 7 communities | 67,487 | 2026-12-10 | MIT |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill that audits codebases for security defects, reviews changes in CI, and can reproduce findings in a sandbox. | 11 people, 10 communities | 89,698 | 2026-12-17 | MIT |
| [gastownhall/beads](https://github.com/gastownhall/beads) | A Dolt-backed CLI issue tracker that gives coding agents persistent task memory as a dependency graph. | 11 people, 4 communities | 29,791 | 2026-12-22 | MIT |
| [cursor/plugins](https://github.com/cursor/plugins) | Official Cursor plugins providing agent skills, workflows and integrations for developer tools, frameworks and SaaS products. | 11 people, 9 communities | 27,204 | 2026-12-23 | No licence stated |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | A skill and local proxy that make coding agents answer more briefly and compress tool output before the model reads it. | 9 people, 6 communities | 128,308 | 2026-12-23 | Apache-2.0 |
| [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) | A Claude Code plugin that runs Codex for code reviews, delegated tasks, and session handoffs. | 9 people, 3 communities | 36,128 | 2026-07-08 | Apache-2.0 |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Adds design commands, review tools and a rule-based detector for UI flaws to AI coding agents. | 9 people, 8 communities | 129,818 | 2026-12-22 | Apache-2.0 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | A pack of engineering workflow skills and slash commands that guide AI coding agents through defining, building, testing, reviewing and shipping. | 7 people, 7 communities | 126,319 | 2026-12-22 | MIT |
| [pingdotgg/t3code](https://github.com/pingdotgg/t3code) | Runs coding agents such as Claude Code and Codex on your machine, controlled from desktop, web, or phone. | 7 people, 5 communities | 108,998 | 2026-12-23 | MIT |
| [blader/humanizer](https://github.com/blader/humanizer) | An agent skill that rewrites AI-sounding English prose, checking 26 writing patterns and optionally matching a writing sample. | 7 people, 3 communities | 83,641 | 2026-12-19 | MIT |
| [danyuchn/asd-ste100-skill](https://github.com/danyuchn/asd-ste100-skill) | A Claude Code skill that rewrites dense or ambiguous English into ASD-STE100 Simplified Technical English. | 6 people, 4 communities | 7,640 | 2026-12-20 | MIT |
| [kunchenguid/firstmate](https://github.com/kunchenguid/firstmate) | Lets one agent direct a crew of coding agents, each in its own git worktree, returning pull requests for review. | 6 people, 4 communities | 9,767 | 2026-12-17 | MIT |
| [can1357/oh-my-pi](https://github.com/can1357/oh-my-pi) | A terminal coding agent, forked from Pi, with LSP, debugger, code execution and subagent tools. | 6 people, 4 communities | 41,828 | 2026-12-23 | MIT |
| [AminBlg/SimpleEnglish](https://github.com/AminBlg/SimpleEnglish) | An agent skill that makes AI agents write plain English, based on ASD-STE100 Simplified Technical English, with an optional strict mode. | 6 people, 4 communities | 4,922 | 2026-12-21 | MIT |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Turns a codebase and its documents into a queryable knowledge graph that AI coding assistants can use. | 5 people, 4 communities | 164,094 | 2026-12-20 | Apache-2.0 |
| [heydamir/unslop](https://github.com/heydamir/unslop) | A skill for Claude Code, Codex and Google Antigravity that audits AI-looking interfaces and redesigns them in passes. | 5 people, 5 communities | 33,048 | 2026-12-18 | CC-BY-4.0 |
| [anthropics/skills](https://github.com/anthropics/skills) | Provides example Agent Skills for Claude, including document, design and development skills, plus a specification and template. | 5 people, 4 communities | 211,005 | 2026-12-22 | No licence stated |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | A command-line proxy that compresses output from shell commands, such as tests, diffs and logs, before AI coding agents read it. | 5 people, 4 communities | 90,837 | 2026-12-18 | Apache-2.0 |
| [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) | A hook for AI coding agents that blocks destructive shell, git and filesystem commands before they execute. | 5 people, 1 community | 6,458 | 2026-12-22 | Custom licence |
| [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) | An MCP server that lets AI assistants configure, manage and automate Home Assistant. | 5 people, 1 community | 8,543 | 2026-12-23 | MIT |
| [lastreload/mnemonic-proxy](https://github.com/lastreload/mnemonic-proxy) | A proxy between coding agent and model server that moves old tool outputs into a SQLite archive, recallable on demand. | 4 people, 3 communities | 100 | 2026-12-22 | MIT |
| [turnstonelabs/turnstone](https://github.com/turnstonelabs/turnstone) | Self-hosted orchestrator that gives LLM agents shell, file, search and web tools and runs them across a cluster. | 4 people, 3 communities | 2,142 | 2026-12-21 | Apache-2.0 |
| [agegr/pi-web](https://github.com/agegr/pi-web) | Local browser interface for the pi coding agent to run sessions, configure models, and inspect project files. | 4 people, 1 community | 8,807 | 2026-12-23 | MIT |
| [akitaonrails/ai-memory](https://github.com/akitaonrails/ai-memory) | A self-hosted server giving AI coding agents shared long-term memory, stored as git-backed markdown, with handoffs between agents. | 4 people, 4 communities | 17,258 | 2026-12-22 | MIT |
| [earendil-works/pi](https://github.com/earendil-works/pi) | An extensible terminal coding agent harness with libraries for multi-provider LLM access, agent runtime and terminal UI. | 4 people, 4 communities | 128,626 | 2026-12-23 | MIT |
| [elie222/rakazo](https://github.com/elie222/rakazo) | Self-hosted platform for AI bots that each have their own memory, routines, apps and computer, using a chosen model. | 4 people, 3 communities | 12,431 | 2026-12-23 | Apache-2.0 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | A plugin for AI assistants that drafts design specifications with project context and reviews them using fresh subagents. | 4 people, 4 communities | 28,000 | 2026-12-22 | Apache-2.0 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | An AI agent that remembers preferences, searches past conversations, and turns complex tasks into reusable skills. | 4 people, 3 communities | 275,551 | 2026-12-23 | Custom licence |
| [stablyai/orca](https://github.com/stablyai/orca) | An agent IDE that runs CLI coding agents in parallel worktrees, with orchestration, diff review, remote hosts and a mobile app. | 4 people, 3 communities | 205,593 | 2026-12-23 | MIT |
| [tontinton/maki](https://github.com/tontinton/maki) | A terminal AI coding agent in Rust that limits context token use and is extendable with Lua plugins. | 4 people, 2 communities | 1,609 | 2026-12-23 | MIT |
| [GoogleCloudPlatform/open-knowledge-format](https://github.com/GoogleCloudPlatform/open-knowledge-format) | Specifies a markdown-with-YAML-frontmatter format for agent-readable knowledge, with a proof-of-concept agent and visualizer; repository is deprecated. | 4 people, 3 communities | 1,712 | 2026-11-18 | Apache-2.0 |
| [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context) | A proxy and plugin between coding agents and model APIs that lets the model compress conversation history into reversible summaries. | 3 people, 1 community | 9,662 | 2026-12-23 | Custom licence |
| [bmad-code-org/BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | Provides agent skills and workflows that guide AI coding tools through planning, designing, building and verifying software changes. | 3 people, 2 communities | 57,222 | 2026-12-23 | Custom licence |
| [Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec) | Adds a spec layer to AI coding assistants so proposals, requirements, design and tasks are agreed before code is written. | 3 people, 2 communities | 77,659 | 2026-12-23 | MIT |
| [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) | A chat-style app that runs multiple AI agents via Claude, Codex or Grok Build, each with its own model, computer and apps. | 3 people, 3 communities | 33,143 | 2026-12-23 | Apache-2.0 |
| [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | MCP server that lets AI assistants control DaVinci Resolve Studio through its official Scripting API. | 3 people, 4 communities | 4,939 | 2026-12-22 | MIT |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | Adds agents, skills, commands, hooks, rules and memory to Claude Code, Codex and other coding agent harnesses. | 3 people, 3 communities | 326,992 | 2026-12-22 | MIT |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Routes coding agents such as Claude Code and Codex to models from free, paid, subscription, or local providers. | 3 people, 3 communities | 81,637 | 2026-12-22 | Custom licence |
| [alvinunreal/oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim) | An OpenCode plugin whose orchestrator delegates coding tasks to specialized agents, each configurable with a different model. | 3 people, 3 communities | 10,635 | 2026-12-22 | MIT |
| [anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime) | Enforces filesystem and network restrictions on agents, MCP servers and other processes at the OS level, without containers. | 3 people, 2 communities | 7,646 | 2026-12-23 | Apache-2.0 |
| [DeusData/codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | MCP server that indexes code, documentation, configuration and infrastructure into a persistent local knowledge graph for coding agents. | 3 people, 1 community | 50,284 | 2026-12-23 | MIT |
| [EveryInc/compound-engineering-plugin](https://github.com/EveryInc/compound-engineering-plugin) | A plugin of skills for AI coding agents covering brainstorming, planning, building, code review and recording learnings for later changes. | 3 people, 2 communities | 26,540 | 2026-12-22 | MIT |
| [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | A memory system for AI agents that stores, recalls and reflects on information, running self-hosted or as a cloud service. | 3 people, 2 communities | 75,924 | 2026-12-22 | MIT |
| [janestreet/agent_skills](https://github.com/janestreet/agent_skills) | Provides agent skills, including a Socratic tutor that makes an LLM teach a chosen topic through questions. | 3 people, 3 communities | 21,322 | 2026-11-30 | MIT |
| [nolabs-ai/nono](https://github.com/nolabs-ai/nono) | Sandboxes AI agents with kernel-enforced limits on files, network and credentials, with auditing and file rollback. | 3 people, 3 communities | 5,552 | 2026-12-22 | Apache-2.0 |
| [openai/codex](https://github.com/openai/codex) | A coding agent from OpenAI that runs in the terminal on your own computer. | 3 people, 3 communities | 139,710 | 2026-12-23 | Apache-2.0 |
| [trycua/cua](https://github.com/trycua/cua) | Lets AI agents operate desktop apps and browsers through CLI and MCP, with tools for local VMs and sandboxes. | 3 people, 3 communities | 36,844 | 2026-12-23 | MIT |
| [vadympetryshyn/effort-pilot](https://github.com/vadympetryshyn/effort-pilot) | A Claude Code plugin that automatically sets the reasoning effort for each turn based on what the message asks. | 3 people, 1 community | 11 | 2026-12-23 | MIT |
| [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) | A voice and screen agent that controls your desktop from spoken requests, using hosted or local models. | 3 people, 3 communities | 40,464 | 2026-12-23 | MIT |

## Image, video and audio generation

ComfyUI nodes, workflows and apps for generating media locally.

| Tool | What it does | Recommended by | Stars | Last push | Licence |
|---|---|--:|--:|---|---|
| [chanon/comfyui-obvpm-timeline](https://github.com/chanon/comfyui-obvpm-timeline) | ComfyUI workflow and timeline nodes for generating, extending, prepending, bridging, editing and looping MiniMax H3 videos. | 14 people, 3 communities | 351 | 2026-10-23 | GPL-3.0 |
| [Haoming02/sd-webui-forge-classic](https://github.com/Haoming02/sd-webui-forge-classic) | A Gradio web interface, continuing Stable Diffusion WebUI Forge, for running recent image and video generation models. | 7 people, 1 community | 1,994 | 2026-12-20 | AGPL-3.0 |
| [Tavris1/ComfyUI-Easy-Install](https://github.com/Tavris1/ComfyUI-Easy-Install) | Installs a portable ComfyUI on Windows with its own Python, preinstalled nodes and a desktop app for managing it. | 6 people, 4 communities | 2,202 | 2026-12-22 | Custom licence |
| [deepbeepmeep/WanGP](https://github.com/deepbeepmeep/WanGP) | A web app that runs open-source models locally to generate video, images, music, speech and 3D assets. | 6 people, 2 communities | 13,508 | 2026-12-21 | Custom licence |
| [Comfy-Org/workflow_templates](https://github.com/Comfy-Org/workflow_templates) | Hosts the official ComfyUI workflow templates and subgraph blueprints. | 6 people, 2 communities | 1,619 | 2026-12-23 | MIT |
| [NikoDemon80/ComfyUI-H3-Motion-Context](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context) | ComfyUI nodes that chain MiniMax H3 video clips so motion and audio continue across the join. | 6 people, 2 communities | 1,541 | 2026-12-12 | GPL-3.0 |
| [MiniMax-AI/MiniMax-H3](https://github.com/MiniMax-AI/MiniMax-H3) | Multimodal model that generates video with stereo audio from text, images, video and audio, bundled with prompt-writing skills. | 6 people, 3 communities | 12,908 | 2026-10-28 | No licence stated |
| [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) | A node-graph interface and engine for running AI models that generate images, video, 3D, audio and text. | 5 people, 4 communities | 152,580 | 2026-12-23 | GPL-3.0 |
| [shootthesound/ComfyUI-Fizgig-H3-Still](https://github.com/shootthesound/ComfyUI-Fizgig-H3-Still) | Two ComfyUI nodes that make MiniMax H3 generate and decode true single-frame still images. | 5 people, 2 communities | 196 | 2026-09-26 | MIT |
| [roycho87/geiru_context_suite](https://github.com/roycho87/geiru_context_suite) | ComfyUI nodes for long MiniMax H3 videos that reduce quality drift across chained clips or overlapping render windows. | 5 people, 2 communities | 253 | 2026-12-23 | GPL-3.0 |
| [roadmaus/ComfyUI-Continuity](https://github.com/roadmaus/ComfyUI-Continuity) | A ComfyUI node that generates AI video and stills from prompts and attached media, with multi-shot timelines and local open-weight models. | 5 people, 2 communities | 173 | 2026-12-22 | MIT |
| [D3voz/openjutsu](https://github.com/D3voz/openjutsu) | Swaps characters or objects in videos locally, using a Next.js front end over ComfyUI workflows with MiniMax H3. | 5 people, 3 communities | 2,960 | 2026-10-30 | MIT |
| [toyxyz/toyxyz_RGBMocap](https://github.com/toyxyz/toyxyz_RGBMocap) | Windows app that uses local AI models to turn video into editable human animation, with retargeting and FBX/VMD export. | 5 people, 2 communities | 5,789 | 2026-12-22 | Custom licence |
| [willmiao/ComfyUI-Lora-Manager](https://github.com/willmiao/ComfyUI-Lora-Manager) | Organizes and downloads LoRAs, checkpoints, recipes and workflows, and sends them to ComfyUI or runs standalone. | 5 people, 2 communities | 1,706 | 2026-12-22 | GPL-3.0 |
| [duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer](https://github.com/duckyshell/ComfyUI-MiniMaxH3-Prompt-Writer) | Turns a short description and optional references into an editable prompt for MiniMax H3 video and image workflows. | 4 people, 2 communities | 351 | 2026-12-22 | MIT |
| [apekshik/anymachine](https://github.com/apekshik/anymachine) | Experimental Blender Python scripts and an agent pipeline for building rigged, animated 3D machines from reference images or generated meshes. | 4 people, 4 communities | 1,690 | 2026-12-09 | MIT |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | Connects Blender to AI assistants through MCP so they can create and modify 3D scenes by running Blender Python. | 4 people, 3 communities | 40,809 | 2026-12-21 | GPL-3.0 |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | A local voice studio for cloning voices, generating speech, dictating into apps, and giving AI agents spoken output. | 4 people, 4 communities | 63,467 | 2026-12-16 | MIT |
| [komikndr/raylight](https://github.com/komikndr/raylight) | ComfyUI multi-GPU nodes that split image or video sequences and model weights across GPUs using Ray. | 4 people, 3 communities | 502 | 2026-12-20 | Apache-2.0 |
| [patch-gg/anymove](https://github.com/patch-gg/anymove) | Turns an AI-generated two-view video into a GLB animation for a rigged creature by tracking its joints in 3D. | 4 people, 2 communities | 826 | 2026-11-13 | Apache-2.0 |
| [Zironic/H3-Optimizations](https://github.com/Zironic/H3-Optimizations) | ComfyUI nodes for MiniMax H3 that reduce peak VRAM use and optionally speed up generation with sparse attention. | 3 people, 2 communities | 207 | 2026-11-17 | No licence stated |
| [ethanfel/ComfyUI-MiniMaxH3-Context-Loop](https://github.com/ethanfel/ComfyUI-MiniMaxH3-Context-Loop) | ComfyUI nodes that build multi-scene MiniMax H3 videos, with per-scene review, retry, checkpointing, resume and final assembly. | 3 people, 2 communities | 598 | 2026-10-14 | GPL-3.0 |
| [Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder](https://github.com/Adudeguyman/ComfyUI-Fantastic-MiniMaxH3-PromptBuilder) | ComfyUI nodes for writing structured MiniMax H3 video prompts and managing reference media and RefMods. | 3 people, 1 community | 365 | 2026-10-17 | MIT |
| [jplenio/Plenio-Music-Production-System](https://github.com/jplenio/Plenio-Music-Production-System) | A ComfyUI suite that turns a text idea into a song with lyrics, editable score, cover art and mastering. | 3 people, 2 communities | 185 | 2026-12-22 | Apache-2.0 |
| [leejet/stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp) | Runs image and video diffusion model inference in plain C/C++ using ggml, with a command-line tool and web UI. | 3 people, 2 communities | 8,431 | 2026-12-22 | MIT |
| [Mozer/ComfyUI-PixelDriftFix](https://github.com/Mozer/ComfyUI-PixelDriftFix) | ComfyUI custom node that realigns edited or upscaled images to the source image to correct pixel drift, stretching and cropping. | 3 people, 1 community | 75 | 2026-11-08 | No licence stated |
| [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Agent skills that generate 2D character sprite sets from an approved still and export them for Godot, Aseprite or web games. | 3 people, 2 communities | 6,958 | 2026-12-05 | MIT |
| [Acly/krita-ai-diffusion](https://github.com/Acly/krita-ai-diffusion) | A Krita plugin for generating, inpainting and outpainting images with AI models, using ComfyUI as its backend. | 3 people, 2 communities | 11,089 | 2026-12-22 | GPL-3.0 |
| [Carasibana/ComfyUI-H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | ComfyUI nodes that track small faces in MiniMax H3 video, regenerate the face crops with H3, and composite them back. | 3 people, 2 communities | 700 | 2026-12-18 | MIT |
| [facok/comfyui-krea2-controlnet](https://github.com/facok/comfyui-krea2-controlnet) | ComfyUI nodes that run Krea2 Control LoRA inference by injecting a VAE-encoded control image latent during sampling. | 3 people, 2 communities | 276 | 2026-07-04 | No licence stated |
| [lumenastrum/clio-style-preview](https://github.com/lumenastrum/clio-style-preview) | A ComfyUI custom node that adds one of 414 art-style text prompts to your prompt, with thumbnail previews. | 3 people, 1 community | 212 | 2026-11-30 | Custom licence |
| [numz/ComfyUI-SeedVR2_VideoUpscaler](https://github.com/numz/ComfyUI-SeedVR2_VideoUpscaler) | ComfyUI custom node and standalone CLI that upscales videos and images using SeedVR2 models. | 3 people, 2 communities | 3,047 | 2026-11-26 | Apache-2.0 |
| [OpenMOSS/MOSS-Image](https://github.com/OpenMOSS/MOSS-Image) | Official code for MOSS-Image, a 5B text-to-image diffusion model with text rendering and spatial layout control. | 3 people, 2 communities | 3,345 | 2026-12-01 | Apache-2.0 |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Creates videos programmatically with React, either written by hand, edited interactively, or generated through an AI agent. | 3 people, 3 communities | 81,010 | 2026-12-23 | Custom licence |
| [StanLukuvka/ComfyUI-SPEED-Sampler](https://github.com/StanLukuvka/ComfyUI-SPEED-Sampler) | ComfyUI sampler nodes that start denoising at low resolution and increase it progressively to speed up video and image generation. | 3 people, 1 community | 132 | 2026-11-20 | Custom licence |

## Evaluation, prompts and utilities

Benchmarks, prompt tools, chat front ends and everything around them.

| Tool | What it does | Recommended by | Stars | Last push | Licence |
|---|---|--:|--:|---|---|
| [ninjahawk/livenerf](https://github.com/ninjahawk/livenerf) | Runs a fixed question panel daily against Claude models to detect performance drift after launch. | 61 people, 10 communities | 2,249 | 2026-12-23 | MIT |
| [aaddrick/claude-desktop-debian](https://github.com/aaddrick/claude-desktop-debian) | Repackages Anthropic's official Linux Claude Desktop .deb into RPM, AppImage and Nix formats, adding a launcher and diagnostics. | 4 people, 3 communities | 5,576 | 2026-12-23 | Apache-2.0 |
| [deepseek-ai/chat-demo](https://github.com/deepseek-ai/chat-demo) | A static browser chat front end that connects directly to the DeepSeek API using your own API key. | 3 people, 1 community | 5,862 | 2026-11-24 | MIT |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | Python utility that converts PDFs, Office files, images, audio and other formats to Markdown for LLM pipelines. | 3 people, 3 communities | 203,770 | 2026-12-14 | MIT |
| [OpenWhispr/openwhispr](https://github.com/OpenWhispr/openwhispr) | Desktop app that dictates speech into text at your cursor, using local or cloud models, with meeting transcription and notes. | 3 people, 3 communities | 13,981 | 2026-12-23 | MIT |
| [SillyTavern/SillyTavern](https://github.com/SillyTavern/SillyTavern) | A front end interface for interacting with large language models, aimed at power users. | 3 people, 3 communities | 37,058 | 2026-12-23 | AGPL-3.0 |

## How a tool gets listed

- We read public Reddit comments that link to a GitHub repository and count people, not links.
- A tool needs recommendations from at least three different people in at least three separate threads.
- Comments by the thread's author, the maintainer, bots, and comments under the project's own launch post are left out.
- A model labels each comment as a recommendation, a neutral mention, a complaint or self-promotion. Only recommendations count. It can be wrong; tell us and we fix it.
- Descriptions are based on each project's README. Archived projects and projects with no push in 180 days are dropped.

## Licences

“Custom licence”, “No licence stated” and “Not open source” mean you should read the project's terms before commercial use. This list is not legal advice.

## Suggest or remove a tool

Open an issue, or email hello@veilo.dev. Maintainers can ask for removal at any time; we act within one working day.
