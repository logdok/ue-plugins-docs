# 06 — Rule Language

*🇬🇧 English | [🇺🇦 Українська](../uk/06-Rule-Language.md)*

The framework has one current rule language. It accepts both simple rules and nested expressions.

## Grammar

```text
rule       := IF expression THEN clause [WITH number]
expression := and_expression { OR and_expression }
and_expression := primary { AND primary }
primary    := clause | "(" expression ")"
clause     := identifier IS { hedge } (identifier | ANY)
hedge      := registered_hedge_identifier
identifier := letter { letter | digit | "_" }
```

`AND` binds more tightly than `OR`; parentheses set explicit grouping:

```text
IF Distance IS Near AND Heat IS High THEN Cooling IS VERY Strong
IF (Distance IS Near OR ClosingRate IS EXTREMELY High) AND Integrity IS NOT Low THEN Threat IS High WITH 0.8
IF Temperature IS ANY AND Pressure IS High THEN Cooling IS Strong
```

`ANY` is antecedent-only and cannot carry a hedge. `WITH` is a finite `0…1` weight applied once to the complete antecedent.

## Hedges

| Word | Transform of `u` |
|---|---|
| `NOT` | `1-u` |
| `VERY` | `u²` |
| `SOMEWHAT` | `√u` |
| `EXTREMELY` | increases contrast around `0.5` |
| `SELDOM` | reduces contrast around `0.5` |

Chains execute right to left. At `u=0.6`, `NOT VERY` is `0.64`, while `VERY NOT` is `0.16`. In an antecedent, a hedge transforms that clause's membership. In a consequent, it transforms the weighted rule strength before implication: `beta = h(alpha)`, then `I(beta, mu(y))`. `RuleActivations` retains `alpha`; detailed consequent contributions, output activations, graphs, and crisp results use `beta`.

The built-in IDs are `NOT`, `VERY`, `SOMEWHAT`, `EXTREMELY`, and `SELDOM`. C++ can register another stable ID before systems are compiled; see [10 — C++ Integration](10-CPP-Integration.md). A registered ID reserves that word as a hedge after `IS`.

## Names and Keywords

Keywords are case-insensitive. Every grammar word is reserved and cannot name a variable or set. Authored names use `FName` and therefore match case-insensitively. For portability, keep identifiers to ASCII letters, digits, and `_`; put localized wording in UI text.

Antecedents reference inputs only and the consequent references an output. Syntax errors carry a source position; unknown names and wrong roles are diagnosed during validation.

## AND, OR, and Weight

Each `AND` uses the selected T-norm and each `OR` the selected S-norm. With `Minimum`, `0.7 AND 0.4 = 0.4`; with `Product`, it is `0.28`. With `Maximum`, `0.7 OR 0.4 = 0.7`; `Probabilistic Sum` gives `0.82`.

Do not simplify fuzzy expressions using Boolean identities. Repeating a condition changes a result under `Product`. Splitting `(A AND B) OR C` into two rules is also not generally equivalent because consequent aggregation may change the result.

## Limits and Tips

- up to 4096 characters and 512 tokens per rule;
- up to 32 parenthesis levels and 8 hedges per clause;
- keep one rule focused on one readable idea;
- duplicate rules reinforce each other under summing aggregation;
- `RuleActivations` follows authored rule indices.

See the [portable hedge specification](../../Specification/Hedges.md) and [07 — Inference And Settings](07-Inference-And-Settings.md).
