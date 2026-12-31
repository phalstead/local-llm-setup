# Local LLM Setup Planner

A single-file static tool that tells you which local LLM engine and which models to run on your hardware. Enter your OS, GPU, RAM, CPU, target context length and GPU count — it tiers the inference engines (LM Studio, Ollama, exllamav2/TabbyAPI, vLLM, MLX, llama.cpp, Radiance, Basalt forks, IPEX-LLM and more) and a 118-model catalog into fits-in-VRAM / CPU-offload / too-big, each with quantization pick, memory budget, config flags and an estimated tok/s.

Everything runs client-side in one `index.html` — no backend, no build step, nothing uploaded. The only external request is the Google Fonts stylesheet.

## Use it

- Open `index.html` directly in a browser, or host it anywhere static (GitHub Pages: repo root, Pages on `main`).
- Hardware auto-detect button fills in GPU, OS and RAM where the browser allows.
- "Copy shareable link" puts the whole rig state in the URL; "Copy plan as text" gives you a markdown report.

## Notes

- Speed figures are estimates: memory-bandwidth-bound decode at ~70% efficiency for llama.cpp-class runtimes; MoE models use active-param size; multi-GPU scales decode roughly linearly.
- The GPU and CPU dropdowns are suggestions only — the fields are free text and any value works.