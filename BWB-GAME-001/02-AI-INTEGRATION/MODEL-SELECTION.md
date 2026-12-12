# Model selection and evaluation

MMC-DEV Lab | BWB-GAME-001 | 2026-12-12 | v0.1 — Internal design draft

Candidates: small local text models (Qwen/Gemma families), optional multimodal Gemma or other compatible vision model, lightweight classifiers/ONNX if justified. Prior lab experience motivates testing, not a BWB performance claim. Confirm exact model versions, redistribution license, runtime compatibility and hardware memory before choosing.

Compare deterministic baseline, small text model and multimodal model on held-out fixtures. Record model hash, quantization, backend commit, hardware, latency, RAM, accuracy, abstention, language and failure cases. Use synthetic and adult-approved non-identifying build photos. Evaluate English, French and Arabic; no cloud fallback without explicit adult authorization. Choose by measured quality and cost, not parameter count.
