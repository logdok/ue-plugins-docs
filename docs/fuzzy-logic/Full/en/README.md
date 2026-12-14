# Fuzzy Logic User Guide

*🇬🇧 English | [🇺🇦 Українська](../uk/README.md)*

**Fuzzy Logic** is a Mamdani fuzzy inference plugin for Unreal Engine. It lets you describe behavior with readable `IF / THEN` rules, smoothly blend several conditions, and get one or more numeric decisions without cascades of hard thresholds.

Systems are stored as reusable `UFuzzySystemAsset`s, can run directly inside a `UFuzzyLogicComponent`, are imported and exported as JSON, are checked by the editor, and are visualized in Slate and UMG.

> Documentation for the **Fuzzy Logic** plugin for Unreal Engine. Current-cycle changes are listed in [Release Notes](Release-Notes.md).

## Quick Start

1. Create a **Fuzzy System** via **Content Browser → Add → Miscellaneous → Data Asset**.
2. Add an input variable `Distance` with range `0…2000` and sets `Near`, `Mid`, `Far`.
3. Add an output `Aggression` with range `0…1` and sets `Cautious`, `Bold`.
4. Write the rules:

   ```text
   IF Distance IS Near THEN Aggression IS Cautious
   IF Distance IS Far THEN Aggression IS Bold
   ```

5. Double-click the Data Asset to open it. On the **Inference** tab, change `Distance` on the left and immediately see the `Aggression` number and graph on the right.
6. Add a **Fuzzy Logic** component to an actor, assign the created `System Asset`, call `Set Input`, then `Evaluate Output`.

## Contents

- [Release Notes](Release-Notes.md) — what's new, what's fixed, and what to watch for when upgrading.
1. [Introduction](01-Introduction.md) — why fuzzy logic is needed and how to read its results.
2. [Quick Start](02-Quick-Start.md) — a minimal working system from Data Asset to Blueprint.
3. [Core Concepts](03-Core-Concepts.md) — variables, sets, rules, results, and surfaces.
4. [Membership Functions](04-Membership-Functions.md) — nine built-in shapes and parameter choices.
5. [Authoring A System](05-Authoring-A-System.md) — building a robust rule base in a Data Asset.
6. [Rule Language](06-Rule-Language.md) — the full `IF / THEN` syntax.
7. [Inference And Settings](07-Inference-And-Settings.md) — norms, implication, aggregation, and defuzzification.
8. [Data Asset Editor](08-Asset-Editor.md) — Details, Variables, Inference, Compile Log, and JSON commands.
9. [Blueprint Integration](09-Blueprint-Integration.md) — the component, the library, and the result structure.
10. [C++ Integration](10-CPP-Integration.md) — modules, the inference engine, and extension.
11. [JSON Presets](11-JSON-Presets.md) — two-way exchange, schema, and API.
12. [Diagnostics And Validation](12-Diagnostics-And-Validation.md) — finding errors in the system and its rules.
13. [UMG Visualization](13-UMG-Visualization.md) — plotting graphs in-game.
14. [Architecture And Performance](14-Architecture-And-Performance.md) — caching, threading, and compute cost.
15. [FAQ](15-FAQ.md) — short answers to common problems.
16. [Demo Content](16-Demo-Content.md) — maps, a separate module, and excluding Demo from the build.
17. [Fuzzy Drone Arena Demo](17-Drone-Arena-Demo.md) — a ready-made example with nine agents.
18. [Fuzzy Turret Defense Demo](18-Turret-Defense-Demo.md) — a turret defending against drone waves with three chained Mamdani systems.
20. [Fuzzy Rocket Landing Demo](20-Rocket-Landing-Demo.md) — a rocket landing with two fuzzy control loops and a free orbital camera.
21. [Fuzzy Canyon Chase Demo](21-Canyon-Chase-Demo.md) — editing the track, volumetric passage checks, and steering a group of drones.
