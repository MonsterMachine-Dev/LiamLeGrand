# AI architecture

MMC-DEV Lab | BWB-GAME-001 | 2026-12-12 | v0.1 — Internal design draft

```mermaid
flowchart TD
 A[Godot client] --> B[Structured build state]
 B --> C[Deterministic rules]
 B --> D[Local AI router]
 D --> E[Tutor / language model]
 D --> F[Engineer / rule explanations]
 D --> G[Vision / optional image]
 D --> H[Challenge authoring assistant]
 C --> I[Qualification result]
 G --> J[Human review]
 J --> K[Reward eligibility service]
 I --> K
```

Tutor gives hints during practice; during qualification assistance follows the challenge policy. Architect proposes challenges for human approval. Mentor adjusts language and level without collecting sensitive profiles. Vision reports visible features and uncertainty, not proof of identity, authenticity or hidden brick counts. The AI cannot award prizes or alter scores. Local structured output, input validation, resource limits, no network by default. Model unavailable → deterministic gameplay remains usable.
