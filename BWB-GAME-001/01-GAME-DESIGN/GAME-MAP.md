# Game map

MMC-DEV Lab | BWB-GAME-001 | 2026-12-12 | v0.1 — Internal design draft

```mermaid
flowchart TD
 A[Parent setup / local profile] --> B[Main menu]
 B --> C[Free Build sandbox]
 B --> D[Level 1 guided learning]
 D --> E[Level 2 qualification]
 E -->|Not yet qualified| D
 E -->|Pass| F[Parent gate]
 F --> G[Level 3+ challenge catalog]
 G --> H[Digital build]
 G --> I[Physical build]
 H --> J[Deterministic check]
 I --> K[Human verification with optional AI]
 J --> L[Eligibility check]
 K --> L
 L -->|Pass| M[Earned reward]
 L -->|Needs improvement| G
 M --> N[Next challenge or free build]
 N --> G
```

Main screens: Home, Builder, Tutorial, Qualification, Challenge catalog, Build review, Parent area, Reward status, optional Events. Sandbox never requires prize participation. Pause/resume locally; no forced streaks or public profiles.
