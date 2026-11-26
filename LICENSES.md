# Licences

## Weights (downloaded by the user's browser from the Hub; **not** redistributed in this repo)
| Weights | Source | Licence | Status |
|---|---|---|---|
| Wan2.1-T2V-1.3B (umT5 encoder + DiT architecture) | Wan-AI | Apache-2.0 | used (via the cgb ONNX conversion) |
| Self-Forcing distilled DiT weights | gdhe17/Self-Forcing | Apache-2.0 (per the pack card) | used |
| TAEHV decoder | madebyollin/taehv | MIT (`LICENSE-TAEHV` ships in the pack) | used |
| ONNX/q4/q8 conversion | `cgb/wan21-self-forcing-onnx-webgpu` | Apache-2.0 per card; "modified derivative, not an official release" | used — keep attribution; single community uploader |
| CLIP ViT-B/32 (quality guard) | Xenova/clip-vit-base-patch32 (from openai/clip-vit-base-patch32) | MIT | loaded on demand, not run in the sandbox |
| MiniMax-H3 | MiniMaxAI | MiniMax H3 Community License — excludes US/EU/UK/KR, forbids improving other models | **NOT shipped, NOT transplanted**; headers read once for the validator report |
| Wan2.2-TI2V-5B | Wan-AI | Apache-2.0 | not used (no browser export) |
| LTX-Video 2B | Lightricks | custom "Open Weights" licence | not used |

## Libraries
typescript (Apache-2.0), vite (MIT), onnxruntime-web (MIT), @huggingface/transformers (Apache-2.0), @huggingface/hub (MIT), @tensorflow/tfjs + tfjs-backend-webgpu (Apache-2.0), **mediabunny (MPL-2.0 — file-level copyleft; unmodified use)**, comlink (Apache-2.0), idb (ISC), zod (MIT), uplot (MIT), fflate (MIT), detect-gpu (MIT), vitest (MIT), playwright (Apache-2.0), @webgpu/types (BSD-3-Clause). Template extras: react, react-dom, tailwindcss, clsx, tailwind-merge (MIT).

Generated clips from the synthetic backend are procedural test patterns, not model outputs.
