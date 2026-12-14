# 07 — Inference And Settings

*🇬🇧 English | [🇺🇦 Українська](../uk/07-Inference-And-Settings.md)*

## Implemented Inference Model

The plugin implements **Mamdani inference**. In plain language, a rule concludes with a readable fuzzy set rather than a ready-made number or formula:

```text
IF Distance IS Near AND Heat IS High
THEN Cooling IS Strong
```

Every partially true rule contributes a shape to the output graph. The plugin combines those shapes and turns the result into one crisp number. This works well for gameplay AI, control, risk scoring, and expert rules because people can read both the rule and its linguistic terms.

Full Sugeno/TSK and Tsukamoto inference are not implemented yet. The current `Weighted Average (Height)` is a fast method within Mamdani, not a hidden Sugeno mode. The plugin uses **Type-1** sets: for each input value, membership is one number in `0…1`. **Type-2**, where the membership grade is itself fuzzy (and interval Type-2 bounds the possible grades by an interval), is not supported yet. Type-1/Type-2 describe how membership is represented; Mamdani/Sugeno/Tsukamoto describe how rules produce an output.

## Four Stages

1. **Fuzzification.** Each crisp input is evaluated against all of its sets.
2. **Rule evaluation.** Antecedent hedges transform clause memberships; operators combine them and `WITH` weights the result.
3. **Implication and aggregation.** Consequent hedges transform the weighted rule strength, implication shapes the output set, and all contributions are combined.
4. **Defuzzification.** The aggregated shape is converted into a crisp number.

## System Settings

| Setting | Options | Effect |
|---|---|---|
| **And Operator** | `Minimum`, `Product` | T-norm for `AND` |
| **Or Operator** | `Maximum`, `Probabilistic Sum` | S-norm for `OR` |
| **Implication** | `Clip`, `Scale` | Applying rule strength to the consequence |
| **Aggregation** | `Maximum`, `Probabilistic Sum`, `Bounded Sum` | Combining rule consequences |
| **Defuzzification Method** | six methods below | Converting the result into a number |
| **Sample Count** | `11…4001`, default `201` | Resolution of the output curve |
| **Missing Input Policy** | `Use Default`, `Error` | Substitute or reject a missing input |
| **Out Of Range Input Policy** | `Clamp`, `Error` | Clamp or reject an out-of-range value |
| **No Activation Policy** | `Range Midpoint`, `Output Default`, `Error` | Behavior for an output with no rule contribution |

The defaults `Minimum`, `Maximum`, `Clip`, `Maximum`, `Centroid`, `201` correspond to a typical Mamdani system.

## T-Norms and S-Norms

`Minimum` makes the weakest condition the limiting factor. `Product` gradually reduces strength for every incomplete condition.

`Maximum` lets the strongest alternative determine `OR`. `Probabilistic Sum = a + b - ab` reinforces several partially true alternatives.

## Implication

- `Clip` cuts off the consequence's membership function at the height of the rule strength. This is classic Mamdani.
- `Scale` multiplies the entire function by the rule strength and preserves its shape. This approach is often called Larsen implication.

## Aggregation

- `Maximum` takes the largest activation at each point.
- `Probabilistic Sum` smoothly reinforces agreeing rules.
- `Bounded Sum` adds activations and caps the sum at one.

Under `Maximum`, duplicate rules don't increase the peak. Under the summing methods they do, so watch for repeats.

## Defuzzification Methods

| Method | Result | Typical use |
|---|---|---|
| **Centroid** | Center of gravity of the area under the curve | Smooth continuous control; the default choice |
| **Bisector** | The point that splits the area in half | Less sensitive to a long thin tail |
| **Mean of Maxima** | Average of all maximum points | Selecting the most-supported result |
| **Smallest of Maxima** | Smallest maximum point | Conservative tie-breaking |
| **Largest of Maxima** | Largest maximum point | Aggressive tie-breaking |
| **Weighted Average** | Weighted average of the consequences' representative values | The fastest method, especially for Singleton |

`Weighted Average` doesn't discretize the output surface and ignores `Sample Count`. In the editor, its aggregated curve is marked as illustrative.

Here `Weighted Average` is the Mamdani height method over each output set's representative value. It is not fuzzylite's Takagi-Sugeno/Tsukamoto `WeightedAverage`, despite the shared short name.

### Choosing a Method Without Extra Mathematics

- **Centroid** — start here. It considers the whole output shape and usually gives the smoothest behavior for speed, aiming, control, or intensity.
- **Bisector** — try this when a long weak tail pulls the result too far. It finds the point that divides the supported area in half.
- **Mean of Maxima** — use the middle of the most strongly supported region while ignoring weaker parts of the graph.
- **Smallest of Maxima** — choose the smaller of equally strong decisions. This is a natural conservative tie-break for speed, power, or risk.
- **Largest of Maxima** — choose the larger of equally strong decisions. This is a natural aggressive tie-break.
- **Weighted Average (Height)** — use it for simple, well-separated output sets or large numbers of evaluations. It is fast, but does not see the complete geometry of the aggregated surface.

For example, if `Slow` has representative value `20` with strength `0.7`, and `Fast` has value `80` with strength `0.3`, the height method returns `(20×0.7 + 80×0.3) / 1 = 38`. `Centroid` instead builds both output shapes and finds the center of gravity of their actual union, so its value can differ.

## Data Status and Fallback

Every input is marked `Supplied`, `Defaulted`, `Clamped`, or `Invalid`. Every output is `Computed`, `Fallback`, or `Invalid`. The policies above define whether substitution is allowed; `Try Get Output` lets callers require a genuinely computed result.

No rule activation and a zero-area output surface have different machine-readable codes. The configured policy may return a fallback, but callers should not treat it as an ordinary decision.

## Sample Count

`201` suits most gameplay tasks. Increase the value when the output range is wide, the shapes are narrow, or higher numeric precision is needed. Decrease it only after profiling. Cost scales with the number of outputs, rules, and samples.
