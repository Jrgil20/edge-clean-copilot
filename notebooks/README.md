# Notebooks — No-Spark Workflow (Google Colab T4)

Run Edge Clean Copilot training, GGUF quantization, and optional CAS evaluation on ephemeral cloud GPUs (such as Colab's free T4, 15 GB VRAM) when the DGX Spark is unavailable.

| Notebook | Purpose | Persistence |
|---|---|---|
| [`colab-workflow.ipynb`](./colab-workflow.ipynb) | Calls `training/train_lora.py`, merges and runs `training/convert_to_gguf.sh`, and optionally runs `evaluation/eval_benchmark.py` against a single `llama-server` | Google Drive by default (`USE_GDRIVE=True`), Hugging Face Hub optional (`PUSH_TO_HF=False`) |

## Quick Notes

- **GPU precision:** T4 (`sm_75`) lacks native BF16 tensor cores. `train_lora.py` now falls back automatically from `bfloat16` to `float16` on non-BF16 CUDA GPUs (instead of `float32`), and accepts `--dtype` to override.
- **Recommended models on T4:** `qwen2.5-coder-1.5b` (default, fast) and `llama-3.2-3b`. `gemma-2-2b` warns about logit soft-capping overflow in `float16`; prefer L4/A100/Spark for Gemma-2.
- **Memory cap:** unlike the shared Spark default (`--memory-fraction 0.70`), the notebook passes `--memory-fraction 0.95` for a dedicated Colab GPU.
- **Secrets:** never paste tokens into cells. Store `HF_TOKEN` in *Colab Secrets* when enabling `PUSH_TO_HF=True`.
