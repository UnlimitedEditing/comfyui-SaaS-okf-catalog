---
id: "KI-008"
title: "Concept Mapping Registry & Verified Weight Destinations"
version: "1.0.0"
type: "model_registry"
tags:
  - concept_mapping
  - model_staging
  - weights
  - huggingface
  - modelscope
sources:
  - "GRAYDIENT-COMPLETE-REFERENCE.md"
  - "GraydientWorkflow-*.json"
---

# KI-008: Concept Mapping Registry & Verified Weight Destinations

Pre-staging model weights via `concept_mapping` ensures models are downloaded directly into `{ComfyUI}/models/` prior to instance boot. This document indexes verified, production-tested model staging locations.

---

## 1. Verified Model Concept Matrix

| Model Family | Sub-type / File | Canonical Source URL | Destination Path under `{ComfyUI}/models/` |
|---|---|---|---|
| **Whisper Large v3** | Model bin | `https://huggingface.co/Systran/faster-whisper-large-v3/resolve/main/model.bin` | `whisper/large-v3/model.bin` |
| **Whisper Large v3** | Config / Tokenizer | `https://huggingface.co/Systran/faster-whisper-large-v3/resolve/main/config.json` | `whisper/large-v3/config.json` |
| **AudioLDM Full** | UNet PyTorch | `https://huggingface.co/cvssp/audioldm-l-full/resolve/main/unet/diffusion_pytorch_model.bin` | `audioldm-l-full/unet/diffusion_pytorch_model.bin` |
| **AudioLDM Full** | VAE / Vocoder | `https://huggingface.co/cvssp/audioldm-l-full/resolve/main/vae/diffusion_pytorch_model.bin` | `audioldm-l-full/vae/diffusion_pytorch_model.bin` |
| **Higgs Audio v3** | Voice Clone Model | `https://huggingface.co/Saganaki22/Higgs-Audio-v3-TTS/resolve/main/model.safetensors` | `tts/higgs-v3/model.safetensors` |
| **LTX-2.5 (i2v)** | Diffusion transformer (22B distilled, int8) | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors` | `diffusion_models/ltx-2.5-22b-distilled-transformer-comfy-int8-convrot.safetensors` |
| **LTX-2.5 (i2v)** | Video VAE | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-bf16.safetensors` | `vae/ltx-2.5-video-vae-bf16.safetensors` |
| **LTX-2.5 (i2v)** | Audio VAE | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/vae/ltx-2.5-audio-vae-bf16.safetensors` | `vae/ltx-2.5-audio-vae-bf16.safetensors` |
| **LTX-2.5 (i2v)** | Main text encoder (Gemma 4 12B, int8) | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` | `text_encoders/gemma4-12b-with-proj-ltx-2.5-comfy-int8-convrot.safetensors` |
| **LTX-2.5 (i2v)** | Prompt-enhancer text encoder (small Gemma 4) | `https://huggingface.co/Comfy-Org/gemma-4/resolve/main/text_encoders/gemma4_e2b_it_bf16.safetensors` | `text_encoders/gemma4_e2b_it_bf16.safetensors` |
| **LTX-2.5 (i2v)** | Spatial upscaler (2x, for two-pass refine) | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors` | `latent_upscale_models/ltx-2.5-latent-spatial-upscaler-x2-bf16-1.0.safetensors` |
| **LTX-2.5 (PinkCherry t2v)** | Undistilled dev finetune (42GB bf16) -- needs distill LoRA @1.0 | `https://huggingface.co/Jacob121294/PinkCherry_NSFW_LTX25/resolve/main/potatoes.safetensor` | `diffusion_models/pinkcherry_ltx25_dev.safetensors` |
| **LTX-2.5 (PinkCherry t2v)** | Distilled LoRA rank 450 (8.9GB, official; use the ungated mirror) | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/loras/ltx-2.5-22b-distilled-lora-450-bf16.safetensors` | `loras/ltx-2.5-22b-distilled-lora-450-bf16.safetensors` |
| **LTX-2.5 (PinkCherry t2v)** | Video VAE, conv variant | `https://huggingface.co/comfyicu/LTX-2.5/resolve/main/vae/ltx-2.5-video-vae-conv-bf16.safetensors` | `vae/ltx-2.5-video-vae-conv-bf16.safetensors` |
| **TripoSG 3D** | STL Generator | `https://huggingface.co/VAST-AI/TripoSG/resolve/main/model.safetensors` | `triposg/model.safetensors` |
| **SAM3 Segmentation** | Checkpoint | `https://huggingface.co/facebook/sam2-hiera-large/resolve/main/sam2_hiera_large.pt` | `sams/sam2_hiera_large.pt` |
| **HunyuanWorld-Mirror** | Model weights | `https://huggingface.co/tencent/HunyuanWorld-Mirror/resolve/main/model.safetensors` | `HunyuanWorld-Mirror/HunyuanWorld-Mirror.safetensors` (deliberately NOT `model.safetensors` -- see rule below) |
| **HunyuanWorld-Mirror** | Config | `https://huggingface.co/tencent/HunyuanWorld-Mirror/resolve/main/config.json` | `HunyuanWorld-Mirror/config.json` |
| **Audio2Face-3D v2.3 Mark** (NVIDIA Open Model License, not gated) | All 11 repo files: `model.json`, `network.onnx`, `network_info.json`, `model_config.json`, `model_data.npz`, `implicit_emo_db.npz`, `bs_skin.npz`, `bs_skin_config.json`, `bs_tongue.npz`, `bs_tongue_config.json`, `trt_info.json` | `https://huggingface.co/nvidia/Audio2Face-3D-v2.3-Mark/resolve/main/<file>` | `audio2face/mark-v2.3/<file>` -- confirmed staged by a live job (render 39o388, rigstudio-a2f-probe, 2026-09-24, model_s 0). `network.trt` is NOT in the repo: build it in-job from `network.onnx` (see KI-007 §13). Do NOT stage Audio2Emotion (licence). |
| **Whisper Medium** (faster-whisper) | `model.bin`, `config.json`, `tokenizer.json`, `vocabulary.txt` (NOT .json, no preprocessor_config -- HF listing checked) | `https://huggingface.co/Systran/faster-whisper-medium/resolve/main/<file>` | `whisper/medium/<file>` -- confirmed staged live (render ZVe419, rig-direct, 2026-09-30) |
| **Ollama qwen3:14b** (Q4_K_M, Ollama library build) | 5 registry blobs: config `78b3b822...`, model `a8cc1361...` (9.28 GB GGUF), template `ae370d88...`, license `d18a5cc7...`, params `cff3f395...` | `https://registry.ollama.ai/v2/library/qwen3/blobs/sha256:<digest>` (no auth, 200) | `ollama/blobs/sha256-<digest>` (Ollama's on-disk blob name) -- confirmed live (render ZVe419); the node writes the manifest itself (KI-007 §16) |
| **Ollama 0.34.2 runtime** (not a model) | `ollama-linux-amd64.tar.zst` (1.43 GB; bin/ + lib/ollama/cuda_v12 used) | `https://github.com/ollama/ollama/releases/download/v0.34.2/ollama-linux-amd64.tar.zst` (302 to GitHub CDN -- concept_mapping follows it) | `rigstudio/ollama/ollama-linux-amd64-v0.34.2.tar.zst` -- confirmed live (render ZVe419) |

---

## 2. Concept Mapping JSON Template

```json
{
  "allow_dynamic": false,
  "concept_name": null,
  "concept_type": null,
  "dynamic_family": null,
  "dynamic_subtype_1": null,
  "dynamic_subtype_2": null,
  "dynamic_type": null,
  "field_mapping": "",
  "is_zipped": false,
  "type": "url",
  "url": "https://huggingface.co/org/repo/resolve/main/model.safetensors",
  "destination": "checkpoints/model.safetensors",
  "weight": null,
  "weight_field_mapping": null
}
```

---

## 3. Pre-Flight Rules for Adding New Concepts
1. Always test that direct downloads from the URL return `HTTP 200`/`302` (a `resolve/main/` link redirects to blob storage — that's success, not a failure) without requiring an interactive HuggingFace auth gate (gated repos must use direct tokens or mirror endpoints).
2. The `destination` must match the exact subfolder expected by ComfyUI's `folder_paths.get_folder_paths(...)` (e.g., `checkpoints`, `clip`, `vae`, `unet`, `whisper`).

---

## 4. Gated HuggingFace Repos — Confirmed Pattern and Fix

* **Failure Mode**: A `concept_mapping` URL from a gated repo (`gated: true`/`"auto"` per the HF API) returns `401 Unauthorized` when Graydient's downloader has no token for it — the file silently never downloads, and the actual error surfaces much later as `'<filename>' not in (list of length N)` inside a `VALIDATE_INPUTS`/COMBO-widget error, which does NOT obviously point back to "the download failed."
* **Confirmed live**: `Lightricks/LTX-2.5` (`gated: "auto"` — auto-approves on accepting the license, but Graydient still has no token) caused exactly this failure.
* **The Fix**: Search HuggingFace for an **ungated mirror with identical filenames** before assuming a workaround is needed. Confirmed pattern: `comfyicu/LTX-2.5` mirrors `Lightricks/LTX-2.5` with byte-identical filenames (`gated: false`, verified via `https://huggingface.co/api/models/<repo>` returning `"gated": false` and a real `curl -sI` returning `302`, not `401`). Swap the `concept_mapping` URL host only — `destination` paths stay identical.
* **Rule**: before wiring any `concept_mapping` entry, check `https://huggingface.co/api/models/<org>/<repo>` for `"gated"` — if not `false`, search for an ungated mirror rather than assuming the workflow will simply fail to deploy.

---

## 5. Destination Filename Must Match the Node's Own Local-Path Resolution Logic — Not the HF Filename

* **Failure Mode**: `tencent/HunyuanWorld-Mirror`'s real HF filename is `model.safetensors`. `LoadHunyuanWorldMirrorModel`'s own `_resolve_model_path()` (confirmed via source read) only checks `models/HunyuanWorld-Mirror/{model_name}`, `models/HunyuanWorld-Mirror/{model_name}.safetensors`, and the fixed fallback `models/HunyuanWorld-Mirror/HunyuanWorld-Mirror.safetensors` — a `destination` of `model.safetensors` (matching the real HF filename) would match none of those, silently falling through to treating the model as a live-downloadable Hub repo id every single run.
* **The Fix**: set `destination` to `HunyuanWorld-Mirror/HunyuanWorld-Mirror.safetensors`, matching the node's fixed-fallback candidate exactly, even though that's not the file's real name on HuggingFace.
* **Rule**: `destination` is not just "wherever ComfyUI's folder convention expects this asset type" (§3 rule 2) — it must match the SPECIFIC node's own local-path resolution logic exactly, which is sometimes a fixed filename unrelated to the source repo's real filename. Read the actual node source for its path-resolution function before assuming the HF filename is fine to reuse as `destination`.

---

## 6. Undistilled LTX-2.5 Finetunes: Keep bf16 and Add the Distill LoRA

* **Context (confirmed live, pinkcherry-ltx25, 2026-10-02)**: community LTX-2.5 finetunes can ship as the undistilled DEV checkpoint (PinkCherry: 42GB bf16). Run it with the official distilled LoRA at strength 1.0 (LoraLoaderModelOnly) and the distilled graph (8+3 manual sigmas, euler_ancestral, CFG 1/1) -- it then samples like the distilled model. A real job ran in 107s on an RTX 5090 (fp8-cast run: base 8 steps ~6s at 1.18 it/s after a one-time 33s model init, refine 3 steps ~11s).
* **Quality finding**: casting the bf16 checkpoint to fp8 at load (`UNETLoader.weight_dtype = fp8_e4m3fn`) with the rank-256 community LoRA gave faded, soft output; weight_dtype `default` (bf16) + the official rank-450 LoRA + the conv video VAE was reported "much better". Three changes together -- not isolated.
* **Rule**: for a dev-weights finetune keep bf16 and use the official rank-450 distill LoRA, staged from the ungated `comfyicu/LTX-2.5` mirror (the Lightricks original is gated, see section 4 -- the official LoRA returned 401 again this session). Rename odd HF filenames (e.g. `potatoes.safetensor`) to `.safetensors` in `destination`.

---

## 7. WorldStereo Light: Destinations Are the Loader's Own Local Paths (confirmed live 2026-10-04)

* **Context**: `VNCCS_LoadWorldStereoLightModel` checks these paths under `{ComfyUI}/models/` before any download and logged "Model cached" / "Using local WorldStereo UMT5 encoder" / "Using local WorldStereo Wan VAE" on the first real job, so concept_mapping pre-staged all of it (15.1GB):
  * `WorldStereoLight/vnccs-worldstereo-memory-dmd-int4.safetensors` (8.39GB) + `WorldStereoLight/vnccs-worldstereo-memory-dmd-int4.json`
  * `clip/WorldStereo_umt5-xxl-encoder-fp8.safetensors` (6.27GB)
  * `vae/WorldStereo_wan_2.1_vae.safetensors` (0.47GB)
  * all from `https://huggingface.co/MIUProject/VNCCS_WorldStereoLight/resolve/main/{models,clip,vae}/...` (ungated, 302/307 verified). Registered in `concept_db.json` as `worldstereo-light-memory-dmd`.
* **Left to runtime (small, worked)**: `hanshanxue/WorldStereo` config.json, `Wan-AI/Wan2.1-I2V-14B-480P-Diffusers` aux files (1.2GB), `Ruicheng/moge-2-vitl-normal`. ~6-10s total; pre-staging them isn't needed.

---

## 8. LTX Ripple FFAF IC-LoRA (confirmed live 2026-10-07)

* **Entry**: `ltx-2.5-ripple` in `concept_db.json` -> `https://huggingface.co/WepeNerd/LTX-Ripple/resolve/main/LTX25_Ripple_v11.safetensors` -> `loras/LTX25_Ripple_v11.safetensors` (654,443,392 bytes, ungated; 302->200 verified). Staged by `concept_mapping` and used by a real job (ripple-ltx25 v3, render `39yNVD`).
* **Base files**: reuse the `ltx-2.5-i2v` entries (distilled int8 transformer, Gemma 4 12B text encoder, audio VAE) from the ungated `comfyicu/LTX-2.5` mirror, plus the **conv** video VAE `vae/ltx-2.5-video-vae-conv-bf16.safetensors` (registered under `ltx-2.5-pinkcherry-t2v`). The author's own list links the gated `Lightricks/LTX-2.5` repo; the mirror worked.
* **Rule**: the Ripple LoRA is loaded with a plain `LoraLoaderModelOnly` (strength 1.35); its safetensors header metadata is empty, so no `reference_downscale_factor` exists and `LTXAddVideoICLoRAGuide.latent_downscale_factor` is the literal 1.0. Mind KI-007 section 24 when titling the loader node in the concept_mapping field_mapping string.

## 9. Qwen Image 2.1 Edit Stack + Viggle Turbo LoRA (confirmed live 2026-10-09, edit-firstframe-qwen21)

Four files, all ungated (`curl -sI` 302 on 2026-10-09), staged by `concept_mapping` before the job and confirmed by real jobs:

| URL | Destination |
|---|---|
| `https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/diffusion_models/qwen_image_2.1_int8_convrot.safetensors` | `diffusion_models/qwen_image_2.1_int8_convrot.safetensors` |
| `https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/text_encoders/qwen3vl_8b_int8_convrot.safetensors` | `text_encoders/qwen3vl_8b_int8_convrot.safetensors` |
| `https://huggingface.co/Comfy-Org/Qwen-Image-2.1/resolve/main/vae/qwen_image_2.1_vae_bf16.safetensors` | `vae/qwen_image_2.1_vae_bf16.safetensors` |
| `https://huggingface.co/Viggle/Qwen-Image-2.1-viggle-turbo/resolve/main/Qwen-Image-2.1-viggle-turbo-4step-lora-r64.safetensors` | `loras/Qwen-Image-2.1-viggle-turbo-4step-lora-r64.safetensors` |

Mirrored in `concept_db.json` under `qwen-image-2.1-edit-turbo`. The PE-I2I text encoder used by the turnaround workflow is a separate, optional file (see `gen_pixel_turnaround_qwen21.py`) and is not in this entry. The LoRA is a diffusers-named file that ComfyUI remaps for QwenImage (works through `LoraLoaderModelOnly`).


## 10. Iris-3B Pixel-Space Stack (confirmed live 2026-10-13, iris3b-t2i-v1 and iris3b-studio-v1)

Four files, all ungated (`curl -sI` 302 on 2026-10-13), staged by `concept_mapping` and confirmed by real jobs:

| URL | Destination |
|---|---|
| `https://huggingface.co/nynxz/iris-3b/resolve/main/iris-3b_bf16.safetensors` | `diffusion_models/iris-3b_bf16.safetensors` |
| `https://huggingface.co/nynxz/iris-3b/resolve/main/iris-3b-depth_bf16.safetensors` | `diffusion_models/iris-3b-depth_bf16.safetensors` |
| `https://huggingface.co/nynxz/iris-3b/resolve/main/loras/iris-3b-upscaler_r128.safetensors` | `loras/iris-3b-upscaler_r128.safetensors` |
| `https://huggingface.co/Comfy-Org/Qwen3-VL/resolve/main/text_encoders/qwen3vl_4b_bf16.safetensors` | `text_encoders/qwen3vl_4b_bf16.safetensors` |

Mirrored in `concept_db.json` under `iris-3b-studio`. These are the **Nynxz/ComfyUI-Iris** layout (flat `diffusion_models/`, stock `UNETLoader`), not ScryptHunter/ComfyUI-Iris, which scans `diffusion_models/iris-3b/` and has its own loader nodes. The t2i-only workflow needs just rows 1 and 4. The original fp32 checkpoint (`speridlabs/iris-3b`, 12 GB) is a different, larger file; the bf16 repack is "a direct cast of the FP32 release" (nynxz README) and is the precision ComfyUI runs it at anyway.


## 11. VOSR 2.0 One-Step Upscaler Bundle (confirmed live 2026-10-13, upscale-vosr2-v2)

Four files from `CSWRY/VOSR` (ungated; `curl -sI` 307/302 redirects on 2026-10-13, not 401), staged into the exact bundle layout `ComfyUI-VOSR2` looks for, and confirmed by a real job (handwriting scan, 2x):

| URL (under `https://huggingface.co/CSWRY/VOSR/resolve/main/`) | Destination |
|---|---|
| `VOSR2/args.json` | `vosr2/VOSR2/args.json` |
| `VOSR2/checkpoints/ema_model.safetensors` (5.58 GB) | `vosr2/VOSR2/checkpoints/ema_model.safetensors` |
| `Qwen-Image-vae-2d/config.json` | `vosr2/VOSR2/Qwen-Image-vae-2d/config.json` |
| `Qwen-Image-vae-2d/diffusion_pytorch_model.safetensors` (178 MB) | `vosr2/VOSR2/Qwen-Image-vae-2d/diffusion_pytorch_model.safetensors` |

Mirrored in `concept_db.json` under `vosr2-upscale`. NOT staged: `torch_cache/checkpoints/dinov2_vitl14_pretrain.pth` (1.2 GB) -- the loader needs it converted to `vosr2/VOSR2/dinov2_vitl14.safetensors` and does so itself via `hf_hub_download` (HF cache). `pre_install_script` pre-warms that cache best-effort; whether the warm-up actually worked on the runner is NOT confirmed (the job succeeded either way).


## 12. OpenMOSS MOSS-Image 5B T2I Stack (confirmed live 2026-10-17, moss-image WF7JAy5a)

Three files from `Comfy-Org/MOSS-Image` (ungated; `curl -sI` 302 redirects on 2026-10-17), staged into standard ComfyUI directories and confirmed by a real job:

| URL (under `https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/`) | Destination |
|---|---|
| `diffusion_models/moss_image_sft_int8_convrot.safetensors` (5.41 GB) | `diffusion_models/moss_image_sft_int8_convrot.safetensors` |
| `text_encoders/qwen3.5_9b_int8_convrot.safetensors` (9.75 GB) | `text_encoders/qwen3.5_9b_int8_convrot.safetensors` |
| `vae/flux2-vae.safetensors` (0.34 GB) | `vae/flux2-vae.safetensors` |

## 13. FastWan 1.3B QAD Latent Upscale Stack (confirmed live 2026-10-17, video-turbo-wanq WFEVAxZX)

Three files from `Kijai/WanVideo_comfy` (ungated; `curl -sI` 302 redirects on 2026-10-17), staged into standard directories for `ComfyUI-WanVideoWrapper` and confirmed by a real job (tiger prompt, 81 frames, 1280x720, 197s total execution):

| URL (under `https://huggingface.co/Kijai/WanVideo_comfy/resolve/main/`) | Destination |
|---|---|
| `Wan2_1-T2V_FastWan_1_3B_bf16.safetensors` (2.77 GB) | `diffusion_models/Wan2_1-T2V_FastWan_1_3B_bf16.safetensors` |
| `taew2_1.safetensors` (21.6 MB) | `vae_approx/taew2_1.safetensors` |
| `umt5-xxl-enc-fp8_e4m3fn.safetensors` (6.27 GB) | `text_encoders/umt5-xxl-enc-fp8_e4m3fn.safetensors` |

Mirrored in `concept_db.json` under `fastwan13-720p`. Total staging size is ~9.06 GB. Note: `WanVideoTinyVAELoader` resolves `taew2_1.safetensors` strictly from `ComfyUI/models/vae_approx/` (not `models/vae/`), which `WanVideoDecode` natively detects as `TAEHV` and decodes in under 1 second without tiling.

## 14. Turbo-MOSS 8-Step DMD Stack (confirmed live 2026-10-18, turbo-moss WFEjObAa / job kDJoyz)

Four files staged into standard ComfyUI directories and confirmed by a real Graydient job (autumn forest shrine, 1024x1024, 8 steps in ~15s inference, job `kDJoyz`):

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/diffusion_models/moss_image_sft_int8_convrot.safetensors` | `diffusion_models/moss_image_sft_int8_convrot.safetensors` | 5.41 GB |
| `https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors` | `text_encoders/qwen3.5_9b_int8_convrot.safetensors` | 9.75 GB |
| `https://huggingface.co/Comfy-Org/MOSS-Image/resolve/main/vae/flux2-vae.safetensors` | `vae/flux2-vae.safetensors` | 0.34 GB |
| `https://huggingface.co/lodestones/MOSS-Image-SFT-8-steps-dmd/resolve/main/lora.safetensors` | `loras/moss_image_sft_8_steps_dmd.safetensors` | 1.19 GB |

Mirrored in `concept_db.json` under `turbo-moss`. Total staging size is ~16.7 GB. Tested and confirmed on Graydient RTX 4090 with `LoraLoaderModelOnly` and `SkipLayerGuidanceDiTSimple` (single_layers="22").

## Fish Audio Drama 3 (ComfyUI-Drama3 pack) -- confirmed live 2026-10-22/23

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/PedroMarinhoDev/Drama-3-ComfyUI/resolve/main/drama3_w4a8experts_bf16.safetensors` | `diffusion_models/drama3_w4a8experts_bf16.safetensors` | 24.6 GB |
| `https://huggingface.co/PedroMarinhoDev/Drama-3-ComfyUI/resolve/main/drama3_codec.safetensors` | `vae/drama3_codec.safetensors` | 1.57 GB |

Mirrored in `concept_db.json` under `drama3-w4a8`. Ungated (HTTP 200 on 2026-10-23). The W4A8 file "falls silent more often" than the 32.7 GB W6A8 / 38.6 GB FP8 files per the pack's notes (not compared here); it ran on 24 GB 4090 and 32 GB 5090 runners with `experts: in RAM`. The FP8/INT8/W6A8 variants are in the same repo.

`qwen3-asr-0.6b` (`https://huggingface.co/PedroMarinhoDev/Qwen3-ASR-ComfyUI/resolve/main/qwen3_asr_0.6b_bf16.safetensors` -> `asr/qwen3_asr_0.6b_bf16.safetensors`, 1.56 GB, HTTP 200) staged and loaded on a runner where the Drama 3 pack's ASR node won the name collision (section 43 of KI-007); only stage it for a glue node that calls the pack's functions, never for the colliding node classes.

## EchoMimicV3 Flash talking-head stack (confirmed live 2026-10-29, echomimic-v3 WFEk1ep7)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/BadToBest/EchoMimicV3/resolve/main/transformer/config.json` | `echo_mimic/transformer/config.json` | 577 B |
| `https://huggingface.co/BadToBest/EchoMimicV3/resolve/main/transformer/diffusion_pytorch_model.safetensors` | `echo_mimic/transformer/diffusion_pytorch_model.safetensors` | 3.41 GB |
| `https://huggingface.co/BadToBest/EchoMimicV3/resolve/main/echomimicv3-flash-pro/config.json` | `echo_mimic/echomimicv3-flash-pro/config.json` | 577 B |
| `https://huggingface.co/BadToBest/EchoMimicV3/resolve/main/echomimicv3-flash-pro/diffusion_pytorch_model.safetensors` | `echo_mimic/echomimicv3-flash-pro/diffusion_pytorch_model.safetensors` | 3.73 GB |
| `https://huggingface.co/TencentGameMate/chinese-wav2vec2-base/resolve/main/config.json` | `echo_mimic/chinese-wav2vec2-base/config.json` | 1.9 KB |
| `https://huggingface.co/TencentGameMate/chinese-wav2vec2-base/resolve/main/preprocessor_config.json` | `echo_mimic/chinese-wav2vec2-base/preprocessor_config.json` | 160 B |
| `https://huggingface.co/TencentGameMate/chinese-wav2vec2-base/resolve/main/pytorch_model.bin` | `echo_mimic/chinese-wav2vec2-base/pytorch_model.bin` | 0.38 GB |
| `https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors` | `clip/umt5_xxl_fp8_e4m3fn_scaled.safetensors` | 6.74 GB |
| `https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/clip_vision/clip_vision_h.safetensors` | `clip_vision/clip_vision_h.safetensors` | 1.26 GB |
| `https://huggingface.co/alibaba-pai/Wan2.1-Fun-V1.1-1.3B-InP/resolve/main/Wan2.1_VAE.pth` | `vae/Wan2.1_VAE.pth` | 0.51 GB |

Mirrored in `concept_db.json` under `echomimic-v3-flash`. About 16 GB total. Every URL answers HTTP 302/307 without a token (checked 2026-10-29; the Comfy-Org repo now redirects to `Comfy-Org/Wan-2.1`, which the downloader follows). The node reads the `echo_mimic/` files from FIXED paths (names must be exact) rather than through a loader, so the destinations above are not negotiable. The `transformer/` pair is the audio-DiT base from the preview repo (the Alibaba root `config.json` is a different class, `WanModel`); the flash file is loaded over it with `strict=False` and logged `missing keys: 0`. The VAE must be the Alibaba `.pth`, loaded through the node's own VAE class, not the Comfy-Org safetensors. Requires the fork `UnlimitedEditing/ComfyUI-EchoMimicV3` (KI-007 section 47).


## Idol (`idol`, gen_idol.py v1, confirmed live 2026-11-07)

| URL | destination | Size |
|---|---|---|
| `https://huggingface.co/Comfy-Org/Idol/resolve/main/diffusion_models/idol_fp16.safetensors` | `diffusion_models/idol_fp16.safetensors` | 0.74 GB |
| `https://huggingface.co/Comfy-Org/Idol/resolve/main/vae/idol_decoder_fp16.safetensors` | `vae/idol_decoder_fp16.safetensors` | 0.58 GB |
| `https://huggingface.co/Comfy-Org/Idol/resolve/main/vae/flux2-vae.safetensors` | `vae/flux2-vae.safetensors` | 0.34 GB |
| `https://huggingface.co/Comfy-Org/Idol/resolve/main/clip_vision/dino_v3_vit_h_bf16.safetensors` | `clip_vision/dino_v3_vit_h_bf16.safetensors` | 1.68 GB |
| `https://huggingface.co/Comfy-Org/BiRefNet/resolve/main/background_removal/birefnet.safetensors` | `background_removal/birefnet.safetensors` | 0.44 GB |

Mirrored in `concept_db.json` under `idol`. All five answer HTTP 302 without a token (checked 2026-11-07) and the run's log reports each as `exists`. Comfy-Org hosts ungated copies of the DINOv3 encoder and FLUX.2 VAE, so the gated originals are not needed. The encoder file is `dino_v3_vit_h_bf16` here, not `dino_v3_vit_h` as in the Nynxz/VAST-AI listings.


## H3 Image pDMD 3-step stack (`h3-image-3step`, gen_h3image_2step.py, confirmed live 2026-11-11)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors` | `diffusion_models/minimax_h3_image_pruned_int8_convrot.safetensors` | 21 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.7 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3-Image/resolve/main/vae/minimax_h3_image_vae_fp16.safetensors` | `vae/minimax_h3_image_vae_fp16.safetensors` | 1.2 GB |
| `https://huggingface.co/akhaliq/minimax-h3-image-pdmd-2step/resolve/main/minimax_h3_pdmd_2nfe_comfyui.safetensors` | `loras/minimax_h3_pdmd_2nfe_comfyui.safetensors` | 1.96 GB |

Mirrored in `concept_db.json` under `h3-image-pdmd-3step`. All four answer HTTP 302 without a token (checked 2026-11-11). Use the `minimax_h3_pdmd_2nfe_comfyui` (fused-qkv ComfyUI layout) LoRA file, not `lora_model_0.safetensors` (diffusers layout), with `LoraLoaderModelOnly`.



## MOSS-SoundEffect / MOSS-VoiceGenerator (`sfx-moss` WFabg6B7, `voice-design-moss` WF7JAgQa, `gen_moss_sfx.py` / `gen_moss_vocalgen.py`, confirmed live 2026-11-14)

Whole-repo staging: `trust_remote_code` loads the `*.py`, tokenizer and config files from the local folder, so those are staged next to the weights (not just the safetensors). Destination layout `moss-tts/OpenMOSS-Team--<repo>/<file>` is what `ComfyUI-MossGlue`'s `MossLocalLoader` reads.

| Repo | Files | Size |
|---|---|---|
| `OpenMOSS-Team/MOSS-SoundEffect` | 4 safetensors shards + index + 14 code/tokenizer/config files | ~16.7 GB |
| `OpenMOSS-Team/MOSS-VoiceGenerator` | `model.safetensors` + 14 code/tokenizer/config files | ~4.2 GB |
| `OpenMOSS-Team/MOSS-Audio-Tokenizer` (both workflows; fp32 codec) | 2 safetensors shards + index + config + 2 code files | ~7.1 GB |

Mirrored in `concept_db.json` under `moss-sound-effect` and `moss-voice-generator` (each includes the codec). The weight files answer HTTP 302 without a token (checked 2026-11-14) and both jobs logged `using staged local copy` for model and codec. Staging all of SoundEffect is ~24 GB, so a fresh machine's first run is slow (the SFX job's `elapsed` was 407 s against `Prompt executed` 64.94 s).


## HyperFlow H3 Flash stacks (`video-hyperflow-h3`, `animate-hyperflow-h3`, `reference-/audio-/omni-/songchain-hyperflow-h3`; `gen_hyperflow_h3_flash.py`, `gen_hyperflow_h3_flash_va.py`, `gen_hyperflow_h3_flash_omni.py`; confirmed live 2026-11-12 to 2026-11-16)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/VideoRebirthAI/hyperflow-h3-flash/resolve/main/fl2va_int8_convrot_comfyui/minimax_h3_fl2va_hyperflow_flash_14b-int8_convrot.safetensors` | `diffusion_models/minimax_h3_fl2va_hyperflow_flash_14b-int8_convrot.safetensors` | 16.0 GB |
| `https://huggingface.co/VideoRebirthAI/hyperflow-h3-flash/resolve/main/ref2va_int8_convrot_comfyui/minimax_h3_ref2va_hyperflow_flash_14b-int8_convrot.safetensors` | `diffusion_models/minimax_h3_ref2va_hyperflow_flash_14b-int8_convrot.safetensors` | 16.4 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.7 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_fp16.safetensors` | `vae/minimax_h3_video_vae_fp16.safetensors` | 5.2 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors` | `vae/minimax_h3_audio_vae_fp32.safetensors` | 0.6 GB |

Mirrored in `concept_db.json` as `hyperflow-h3-flash-fl2va` (t2v, i2v, audio2va) and `hyperflow-h3-flash-ref2va` (reference, omni, songchain). All five answer HTTP 302 without a token (checked 2026-11-16). The `*_comfyui/` single-file checkpoints are the ones the Flash node pack reads; the folders next to them (`*_int8_convrot/`, `*_bf16/`, `*_gguf/`) are for other runtimes. The same `Comfy-Org/MiniMax-H3` text encoder and VAEs serve the full-size H3 workflows. Licence: MiniMax H3 Community License (EU/UK/KR/US territory exclusions, hosting needs safeguards): keep the workflows private until reviewed.


## PAN 2 (IFM/PAN2) INT8 ConvRot on ComfyUI core (confirmed live 2026-11-20, `pan2-native` WFE893Ya, `gen_pan2_native.py` v1)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/Comfy-Org/PAN2/resolve/main/diffusion_models/pan2_int8_convrot.safetensors` | `diffusion_models/pan2_int8_convrot.safetensors` | 26.7 GB |
| `https://huggingface.co/Comfy-Org/PAN2/resolve/main/text_encoders/qwen3.5_9b_int8_convrot.safetensors` | `text_encoders/qwen3.5_9b_int8_convrot.safetensors` | 9.75 GB |
| `https://huggingface.co/Comfy-Org/PAN2/resolve/main/vae/wan2.2_vae.safetensors` | `vae/wan2.2_vae.safetensors` | 1.4 GB |

Mirrored in `concept_db.json` as `pan2-int8`. All three answer HTTP 302 without a token (checked 2026-11-20). The same repo also has the bf16 files (`pan2_bf16.safetensors` 67.4 GB, `qwen3.5_9b_bf16.safetensors` 19.3 GB), mirrored at `orz99/PAN2`. The int8 DiT stores the adaLN as a `[4097, 192]` curve table (`adaln_t_table`) with folded fp32 weights (max modulation error 1.3e-4, per the ComfyUI PR); the original diffusers layout still loads. Needs ComfyUI >= v0.46.0 (CLIPLoader type `pan2`, see KI-007 section 54). The earlier community fp8 repack `zombothe26/pan2-fp8` (33.7 GB, per-tensor scaled, for our custom port only) is superseded. Licence: Apache-2.0 (IFM/PAN2); Qwen3.5-9B and the Wan 2.2 VAE keep their own licences.


## pi-H3 (Lakonik) 2/4-step MiniMax H3 with DWD on ComfyUI core + ComfyUI-piFlow (confirmed live 2026-11-23, `omni-pih3` WFE9LpRX, `gen_pih3_omni.py` v2)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors` | `diffusion_models/minimax_h3_fl2va_pruned_int8_convrot.safetensors` | 21.0 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.7 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors` | `vae/minimax_h3_video_vae_int8_convrot.safetensors` | 2.8 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors` | `vae/minimax_h3_audio_vae_fp32.safetensors` | 0.6 GB |
| `https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_2step_dwd_adapter_int8_convrot.safetensors` | `loras/pi_h3_2step_dwd_adapter_int8_convrot.safetensors` | 2.2 GB |
| `https://huggingface.co/Lakonik/pi-H3/resolve/main/pi_h3_4step_dwd_adapter_int8_convrot.safetensors` | `loras/pi_h3_4step_dwd_adapter_int8_convrot.safetensors` | 2.2 GB |

Mirrored in `concept_db.json` as `pih3-dwd-fl2va`. All six answer HTTP 200 after redirect without a token (checked 2026-11-23). Needs `https://github.com/Lakonik/ComfyUI-piFlow` in `requirements.github`. The repo also has the non-DWD adapters (`pi_h3_2step_adapter/`, `pi_h3_4step_adapter/`, full precision, VAE decode) that we did not use. The pi-H3 adapters are MiniMax H3 Community License derivatives: keep workflows private unless Jacob decides otherwise (he published `omni-pih3` on 2026-11-23).

## Open Vision Banana (FunAILab) FLUX.2 klein base 9B task model (confirmed live 2026-11-25, `vision-banana` WFEpwoQX, `gen_vision_banana.py`)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/latentastronaut/open-vision-banana-comfyui/resolve/main/ovb_9b_nonzeroshot_avg_int8_convrot.safetensors` | `diffusion_models/ovb_9b_nonzeroshot_avg_int8_convrot.safetensors` | 9.44 GB |
| `https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/text_encoders/qwen_3_8b_fp8mixed.safetensors` | `text_encoders/qwen_3_8b_fp8mixed.safetensors` | 8.66 GB |
| `https://huggingface.co/Comfy-Org/Flux-2-Klein-9B/resolve/main/split_files/vae/flux2-vae.safetensors` | `vae/flux2-vae.safetensors` | 0.34 GB |

Mirrored in `concept_db.json` as `vision-banana`. All three answer HTTP 200 after redirect without a token (checked 2026-11-25). The official FunAILab repo is 36 GB fp32 diffusers shards; the latentastronaut ComfyUI int8 conversion is the one to use. Needs `https://github.com/UnlimitedEditing/ComfyUI-OVBGlue` in `requirements.github`.


## nemotron-image (Nemotron-Labs-Image-30B-A3B, confirmed live 2026-11-26)

| Source URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/PedroMarinhoDev/Nemotron-Labs-Image-ComfyUI/resolve/main/nemotron_labs_image_30b_a3b_w4a8_int8dense.safetensors` | `diffusion_models/nemotron-image/nemotron_labs_image_30b_a3b_w4a8_int8dense.safetensors` | 21.6 GB |
| `https://huggingface.co/PedroMarinhoDev/Nemotron-Labs-Image-ComfyUI/resolve/main/nemotron_labs_image_tokenizer_bf16.safetensors` | `vae/nemotron-image/nemotron_labs_image_tokenizer_bf16.safetensors` | 1.24 GB |

Mirrored in `concept_db.json` as `nemotron-image`. Both answer 302 without a token (checked 2026-11-26). Other precisions in the same repo: `_w4a8` (22.7 GB), `_w6a8` (30 GB), `_int8_convrot` (35.5 GB), `_bf16` (65 GB, needs ~80 GB RAM). NVIDIA License, research/evaluation only: keep private. See KI-007 section 57.


## trisulero-h3 (OliviaRossi Tri-PRISM MiniMax H3 merge) + ReDiverse LoRA (confirmed live 2026-11-26, `trisulero-h3` WFXzOPQE, `gen_sulphur_h3.py`)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion/resolve/main/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_int8_convrot.safetensors` | `diffusion_models/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_int8_convrot.safetensors` | 21.1 GB |
| `https://huggingface.co/OliviaRossi/Minimax-H3-Sulphur3-10Erosmax-SingularityV2-TriPrism-TurboFusion/resolve/main/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_h3tiny17b_int8_convrot.safetensors` | `diffusion_models/Sulphur3_10ErosMax_SingularityV2_TriPRISM_TurboFusion_realism_h3tiny17b_int8_convrot.safetensors` | 17.2 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.7 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors` | `vae/minimax_h3_video_vae_int8_convrot.safetensors` | 2.8 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors` | `vae/minimax_h3_audio_vae_fp32.safetensors` | 0.6 GB |
| `https://huggingface.co/kabachuha/ReDiverse-MiniMax-H3-Comfy/resolve/main/rediverse_ft_h3_vanilla_comfyui.safetensors` | `loras/rediverse_ft_h3_vanilla_comfyui.safetensors` | 0.43 GB |

Mirrored in `concept_db.json` as `trisulero-h3`. All six answer HTTP 302 without a token (checked 2026-11-26). The merge repo also has `..._pruned_w6a8_g32` (16.1 GB, needs ComfyUI >= 0.45, which the runner has), `..._pruned_w4a8_mixed` (12.6 GB) and `..._bf16` (40.3 GB): not staged. No extra node repo beyond `https://github.com/yolain/ComfyUI-Easy-Use` (for the LoRA stack). cu130 torch wheels in `requirements.pip` (KI-007 sec 55 and 58). MiniMax H3 Community License derivative: Jacob published it on 2026-11-26.


## ultima-h3 (sodawelking/faschist `UltimaLv120Turbo int8-convrot_`, MiniMax H3 Turbo fine-tune, confirmed live 2026-11-27, `ultima-h3` WFXMeBrX v4, `gen_ultima_h3.py`)

| URL | Destination | Size |
|---|---|---|
| `https://huggingface.co/sodawelking/faschist/resolve/main/UltimaLv120Turbo%20int8-convrot_.safetensors` | `diffusion_models/UltimaLv120Turbo_int8-convrot.safetensors` | 21.0 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | `text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` | 15.7 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_video_vae_int8_convrot.safetensors` | `vae/minimax_h3_video_vae_int8_convrot.safetensors` | 2.8 GB |
| `https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors` | `vae/minimax_h3_audio_vae_fp32.safetensors` | 0.6 GB |

Mirrored in `concept_db.json` as `ultima-h3`. The checkpoint URL answered HTTP 200 (20,967,647,456 bytes) without a token on 2026-11-27. The filename has a SPACE (`%20` in the URL) and was renamed on the repo minutes before it was read (it was `Ultima NSFW Lv120 Hybrid pruned Turbo int8-convrot_.safetensors`), so re-check the URL if a restore ever fails to download; the destination is a space-free name on purpose. The repo (`sodawelking/faschist`, 132 GB, 11 files, no model card) also holds `dasiwa_minimax_h3_ref2va_v5xs_pruned_graviton_turbo_int8_row-wise_convrot_runtime_mixed.safetensors` (21 GB, not staged) and several MOSS image checkpoints. Weights licence not stated: kept PRIVATE.


## Kandinsky 6 Lite Distill (INT8 ConvRot, T8 pack; confirmed live 2026-11-29, `video-kandinsky` WFXZvo9X v4+, `animate-kandinsky` WFXYGV5a v8+, `gen_kandinsky6_lite_distill.py`)

| URL (all under `https://huggingface.co/t8star/Kandinsky-Comfy/resolve/main/`) | Destination | Size |
|---|---|---|
| `diffusion_models/k6_lite_distill_int8_convrot.safetensors` | `diffusion_models/k6_lite_distill_int8_convrot.safetensors` | 3.77 GB |
| `text_encoders/qwen_2.5_vl_7b.safetensors` | `text_encoders/qwen_2.5_vl_7b.safetensors` | 16.6 GB |
| `text_encoders/clip_l.safetensors` | `text_encoders/clip_l.safetensors` | 0.25 GB |
| `vae/hunyuan_video_vae_bf16.safetensors` | `vae/hunyuan_video_vae_bf16.safetensors` | 0.49 GB |
| `audio_vae/v1-44.pth` | `audio_vae/v1-44.pth` | 1.22 GB |
| `audio_vae/bigvgan_vocoder/config.json` | `audio_vae/bigvgan_vocoder/config.json` | 1 KB (307 redirect) |
| `audio_vae/bigvgan_vocoder/bigvgan_generator.pt` | `audio_vae/bigvgan_vocoder/bigvgan_generator.pt` | 0.49 GB |

Mirrored in `concept_db.json` as `kandinsky6-lite-distill`. All seven answered 302/307 without a token on 2026-11-29 (`curl -sI`, sizes from `X-Linked-Size`). The same repo also holds `k6_lite_int8_convrot.safetensors` (4.87 GB, base, 50 steps cfg 5) and `k6_pro_distill_int8_convrot.safetensors` (34.97 GB), not staged or tested. The runner log marked the DiT and the audio files `mirror-fetched` and the Qwen / CLIP / VAE files `exists` (already on the platform). The repo's `audio_vae/` and the node pack's folder lookup worked unchanged; keep `config.json` beside `bigvgan_generator.pt`. Licences: Kandinsky DiT MIT; the TOD audio decoder `v1-44.pth` is CC BY-NC 4.0 (MMAudio / Sony Research); the HunyuanVideo VAE keeps Tencent's community territory and usage limits.

## SANA-Video 2B 480p LongLive (diffusers layout, 17 files, ~14 GB)

Base `https://huggingface.co/Efficient-Large-Model/SANA-Video_2B_480p_LongLive_diffusers/resolve/main/`, each file staged to `sana_longlive/<same relative path>`: `model_index.json`, `scheduler/scheduler_config.json`, `text_encoder/` (config, index, 2 shards = 5.2 GB), `tokenizer/` (5 files), `transformer/` (config, index, 2 shards = 8.2 GB), `vae/` (config + 0.5 GB safetensors). Use the top-level folders; the repo's `longsana/` copy is identical. Mirrored in `concept_db.json` as `sana-video-longlive`. Spot-checked with `curl -sI` on 2026-11-29 (302/307, no token; Apache-2.0, not gated), and the real job loaded all of it (`Loading checkpoint shards 2/2`, ~10 s).
