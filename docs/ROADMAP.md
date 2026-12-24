# Roadmap de Mejora — `edge-clean-copilot`

Plan operativo derivado de [`docs/next-steps.md`](next-steps.md), separado por lo que requiere CPU/remoto frente a GPU.

## Fase 1 — CI automatizado (CPU / sin GPU)
- [ ] Crear `.github/workflows/ci.yml` que ejecute en pushes y PRs a `main`:
  - Pruebas Python (`pytest test_status.py` y checks de dataset/evaluación sin GPU).
  - Pruebas del CLI hexagonal (`cd cli && npm ci && npm test`).
- [ ] Confirmar que los badges de `README.md` y `es/README.md` reflejen CI y resultados reales.

## Fase 2 — Diversidad y calidad del dataset (CPU / sin GPU)
- [ ] Superar el cuello de botella actual (**18 prompts distintos** en el split con el que se entrenó el modelo publicado).
- [ ] Diseñar al menos 80–150 escenarios distintos de refactorización TypeScript hacia Clean Architecture / DDD (entidades, casos de uso, puertos/adaptadores, repositorios, anti-patrones y casos negativos donde no debe sobre-ingenierizar).
- [ ] Regenerar splits con `split_dataset.py` verificando `overlap = 0` entre train y holdout con `status.py`.

## Fase 3 — Reentrenamiento y publicación (GPU / DGX Spark)
- [ ] Entrenar nueva iteración LoRA sobre `Qwen2.5-Coder-1.5B-Instruct` (o comparar con 3B/4B).
- [ ] Exportar y cuantizar a GGUF (`training/convert_to_gguf.sh`) y correr evaluación controlada contra el holdout limpio.
- [ ] Actualizar `MODEL_CARD.md`, `es/MODEL_CARD.md` y subir versión v2 a Hugging Face (`training/upload_to_hf.sh`).
