# Release Notes

*🇬🇧 English | [🇺🇦 Українська](../uk/Release-Notes.md)*

A short summary of each release — what is new, what is fixed, and anything worth knowing
before you upgrade. Newest first.

---

## 2.0

The second major release. **Unreal Engine 5.8.**

### Rule Language

**Expressions with parentheses.** A rule can mix `AND` and `OR`. `AND` binds tighter, and parentheses set the order explicitly: `IF (A IS Low OR B IS High) AND C IS Near THEN …`. `ANY` in an antecedent is a condition that always holds fully (degree 1). See [06 — Rule Language](06-Rule-Language.md).

**Hedges.** `VERY`, `SOMEWHAT`, `EXTREMELY` and `SELDOM` modify a condition's degree in the antecedent or a rule's strength in the consequent. Custom hedges are registered from C++ with a stable ID and `SemanticVersion`. See [06 — Rule Language](06-Rule-Language.md) and [10 — C++ Integration](10-CPP-Integration.md).

### Dependable Results

**Policies for incomplete data.** **Missing Input Policy**, **Out Of Range Input Policy** and **No Activation Policy** decide what happens to a missing input, an out-of-range value, and an output no rule fired for: substitute a value or report an error. See [07 — Inference And Settings](07-Inference-And-Settings.md).

**Statuses and strict outputs.** A result carries input and output statuses and machine-readable diagnostic codes. **Try Evaluate Output** returns an output only when it is a real answer rather than a fallback. `NaN` and infinite values are rejected at the evaluation boundary. See [09 — Blueprint Integration](09-Blueprint-Integration.md).

**Atomic model replacement.** **Try Apply Inline System** and JSON import validate a candidate first. On any error the previous system stays unchanged.

### Explaining Decisions

**Rule tracing.** `Trace Level = Rules` reports each rule's strength, and `Detailed` every condition and operator. A result includes the exact consequent contributions.

**Conflicts.** An author can declare pairs of incompatible consequents. The result reports when both cross their thresholds. See [12 — Diagnostics And Validation](12-Diagnostics-And-Validation.md).

**Coverage analysis.** **Analyze Coverage 1D** and **2D** evaluate a system over a grid and show points without a real answer, rules that never fired, and conflicts. The asset editor has a Coverage tab for the same check.

### Demos

The [Fuzzy Rocket Landing Demo](20-Rocket-Landing-Demo.md) lands a rocket with two fuzzy control loops. The [Fuzzy Canyon Chase Demo](21-Canyon-Chase-Demo.md) adds an editable canyon with tunnels, a bridge, pillars, and a narrow cleft that drones pass on their side.

### Before Upgrading

- The JSON schema is now `3`. Import accepts only the current schema, so presets saved by 1.0 (schema `2`) are not converted automatically. Export them again from the updated editor or update the files by hand following [11 — JSON Presets](11-JSON-Presets.md).
- Runtime modules list these platforms: Win64, Mac, IOS, Android, Linux, LinuxArm64, TVOS, and VisionOS.

---

## 1.0

The first public release. **Unreal Engine 5.8.**

### What's in it

**A complete Mamdani fuzzy inference engine.** Author fuzzy systems as reusable
`UFuzzySystemAsset` data assets or inline on a `UFuzzyLogicComponent`, with readable
`IF / THEN` rules (`AND`, `OR`, `NOT`, `WITH`) instead of cascades of hard thresholds. See
[03 — Core Concepts](03-Core-Concepts.md) and [06 — Rule Language](06-Rule-Language.md).

**Nine built-in membership-function shapes**, plus support for custom shapes authored in C++
as a `USTRUCT` derived from `FFuzzyMembershipFunction` — discovered automatically by the
editor, JSON serialization, and drawing code through reflection, no central switch to update.
See [04 — Membership Functions](04-Membership-Functions.md).

**Full control over the inference math.** Selectable T-norms and S-norms for `AND`/`OR`,
`Clip` or `Scale` implication, three aggregation strategies, and six defuzzification methods
(`Centroid`, `Bisector`, `Mean/Smallest/Largest of Maxima`, `Weighted Average`). See
[07 — Inference And Settings](07-Inference-And-Settings.md).

**A live asset editor.** The Data Asset editor's Inference tab drives every input from
sliders while showing live output numbers, aggregated curves, and rule firing strengths side
by side — plus a Compile Log with per-rule diagnostics. See
[08 — Data Asset Editor](08-Asset-Editor.md).

**Two-way JSON exchange.** Export a system to a portable, versioned JSON preset and reimport
it elsewhere — validated end to end before anything on disk changes, in the editor, in
Blueprint, or in C++. See [11 — JSON Presets](11-JSON-Presets.md).

**Multiple outputs per system**, each independently ruled and defuzzified, so one system can
drive aggression, speed, and altitude at once. See
[05 — Authoring A System](05-Authoring-A-System.md).

**Full Blueprint and C++ surfaces.** `UFuzzyLogicComponent` and `UFuzzyLogicStatics` cover
setting inputs, evaluating, and inspecting results from Blueprint; `FFuzzyInferenceEngine` is
a plain value type usable on the stack or in a subsystem from C++. See
[09 — Blueprint Integration](09-Blueprint-Integration.md) and
[10 — C++ Integration](10-CPP-Integration.md).

**Shared systems for crowds.** `UFuzzyLogicSubsystem` compiles each system asset once and shares
the compiled form with every agent that uses it, instead of a copy and a compilation per actor —
so a hundred agents on one behaviour pay for it once. Available from Blueprint and C++, and safe
to evaluate from worker threads. See
[14 — Architecture And Performance](14-Architecture-And-Performance.md#memory-per-agent).

**UMG plotting helpers.** `FuzzyLogicUMG` draws membership functions, aggregated surfaces, and
value markers straight into a widget's `On Paint`, using the exact curve the engine used to
decide. See [13 — UMG Visualization](13-UMG-Visualization.md).

**Two runnable demo scenes.** Fuzzy Drone Arena (nine agents sharing one system) and Fuzzy
Turret Defense (three chained Mamdani systems driving a turret's threat assessment, tracking,
and fire control) ship in the plugin and can be excluded from a packaged build. See
[16 — Demo Content](16-Demo-Content.md),
[17 — Fuzzy Drone Arena Demo](17-Drone-Arena-Demo.md), and
[18 — Fuzzy Turret Defense Demo](18-Turret-Defense-Demo.md).

### Upgrading

Nothing to upgrade from — this is the first release. Start at the
[Quick Start](README.md#quick-start).

---

The plugin's own `CHANGELOG.md` is not shipped separately; this page is the record of what each
release contains.
