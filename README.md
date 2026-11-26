# samry.ei

Text-to-video that runs in the browser (TypeScript, ONNX Runtime Web / WebGPU), with a device-tier planner, an in-browser LoRA training module, and a plain HTML/CSS UI (EN/AR, RTL, dark/light).

**Read first:** this build could not run the real 1.3 B model end-to-end (sandbox: 2 GB RAM, no GPU). The real driver was validated piece by piece against the real weights; full generations in the acceptance run use a clearly-labelled **synthetic** backend. Details: `docs/measurements.md`.

## Run (3 commands)
```bash
npm install && npm run build            # → dist/index.html (single file)
npx vitest run                           # 38 unit tests
npx playwright install chromium && node tests/e2e/run.mjs --webgpu   # real-browser acceptance (also --nogpu)
```
Serve `dist/index.html` over `https://` or `http://localhost` (OPFS, WebGPU, WebCodecs need a secure context). In the app: **Models → Download** (≈ 4.6 GB, cached in OPFS, resumable), choose backend *Wan 2.1 Self-Forcing*, Generate.

## Layout
`src/device` detection + tiering · `src/planner` plan/memory/time · `src/models` registry, OPFS store, validator · `src/pipeline` orchestrator, Wan ORT backend, synthetic backend, RoPE/patchify/fp16 · `src/train` LoRA/trainer/limits/zip · `src/video` encode + metrics · `src/workers` · `src/ui` · `tools/convert` offline/validation scripts · `docs/` research, architecture, measurements, transplant report, e2e artifacts.

Transplant report: `npx esbuild tools/convert/transplant-report.ts --bundle --platform=node --format=esm --outfile=tools/convert/out/transplant-report.mjs && node tools/convert/out/transplant-report.mjs` (needs the header JSONs from `tools/convert/fetch-headers.mjs`; exits non-zero when blocked).
