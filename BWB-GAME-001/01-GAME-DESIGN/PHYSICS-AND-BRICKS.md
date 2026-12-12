# Physics and bricks

MMC-DEV Lab | BWB-GAME-001 | 2026-12-12 | v0.1 — Internal design draft

Represent each piece by catalog ID, geometry, connector frames, color, transform and connection graph. Use integer/grid snapping where applicable; support legal rotations, collision detection and undo. Keep render mesh separate from collision and connection metadata. Validate overlaps and connectivity before simulation.

Begin with independently modeled generic bricks and small fixture sets. Do not distribute branded meshes, instructions or catalogs without rights review. Approximate stability checks are educational only, not certification of real load-bearing structures. Test dangling pieces, illegal rotations, disconnected components, color substitutions, extra pieces and valid symmetric alternatives. Logic/electronics puzzles from the historical transcript are an optional later module, not the core MVP.
