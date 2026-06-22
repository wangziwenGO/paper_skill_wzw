# Conclusion Section Structure

This document defines the canonical structure and writing rules for the Conclusion section of an algorithmic/methods paper. The Conclusion's job is to **close the argument with evidence-anchored contribution, bounded scope, and grounded future work.**

## Section Structure (Mandatory)

The Conclusion follows a three-part close, typically in two paragraphs:

```
P1:  Central contribution + key evidence + mechanism validation summary
P2:  Limitations → future work (grounded in specific limitations, not generic)
```

### P1: Contribution and Evidence

**Job:** Restate what the paper accomplished, anchored in the strongest quantitative evidence.

**Rules:**
- Open with the framework name and its core design principle (one sentence).
- Name the key modules with their one-line purpose — do NOT redescribe the architecture. The reader has already read Methodology.
- Give representative quantitative evidence: the strongest headline number (e.g., 30-day MSE, improvement margin), plus one robustness or mechanism-validation number.
- If the paper has mechanism-validation experiments, summarize their conclusion in one clause each — "X confirms that Y operates as designed."
- **Do not** introduce terminology the reader hasn't seen.
- **Do not** use self-evaluative adverbs ("innovatively", "remarkably", "powerfully").
- **Do not** repeat "In summary" or "To conclude" when the section heading already says "Conclusion".

**Word budget:** ~100–140 words.

### P2: Limitations and Future Work

**Job:** State the boundary of the current work (what it does NOT cover), then propose next steps that grow directly from those boundaries.

**Rules:**
- Limitations come FIRST in P2. Do not jump directly to future work without acknowledging scope.
- Each limitation must be specific and traceable to the study design:
  - **Wrong:** "This study has several limitations."
  - **Right:** "The current framework assumes fixed SEIR parameter ranges rather than learning them from data."
- Limitations must NOT undermine the paper's core contribution. Avoid "single-disease" or "single-dataset" wording that invites the reviewer to dismiss the results. Frame limitations as design choices with clear extension paths, not as fatal flaws.
- Each future direction must logically follow from a stated limitation.
- Future work should reference specific modules or mechanisms from the paper (e.g., "the same physics-embedded attention mechanisms that PGVA provides"), showing the framework's extensibility rather than proposing unrelated ideas.
- **Do not** propose generic future work ("explore more datasets", "improve performance"). Each direction must connect to a concrete architectural or experimental choice in the current paper.

**Word budget:** ~60–90 words.

## Overclaim Checklist

Before finalizing the Conclusion, verify every claim against evidence:

| Claim type | Evidence required | Red flag |
|-----------|-------------------|----------|
| "outperforms" | Table 1, multi-horizon, with specific margin | "consistently outperforms" without numbers |
| "robust" | Fig 7 or equivalent perturbation experiment | "robust" without retention percentages |
| "interpretable" | User study, clinical validation, or controlled attention experiment with human evaluation | Using mechanism validation (e.g., "attention aligns with SEIR") as "interpretability" |
| "solution" or "system" | Deployment evidence, real-world integration | "provides a solution" when only tested on benchmark data |
| "generalizes" | Multi-dataset, multi-domain evaluation | Claiming generalization from single-dataset results |

**Key distinction:** Mechanism validation ≠ interpretability. Showing that PGVA attention shifts align with SEIR Jacobian coupling validates that the module works as designed. It does NOT demonstrate that a human can understand the model's decisions. Use "mechanism validation" or "confirms that X operates as designed" — not "interpretability."

## Language Rules

- **No self-praise.** Delete "innovatively", "remarkably", "powerfully", "successfully".
- **No new information.** Every concept, term, and number in the Conclusion must have appeared earlier in the paper.
- **No "In summary" / "To conclude."** The section heading already says this is the conclusion.
- **Specific numbers over adjectives.** "Reduces 30-day MSE by 9.1%" beats "significantly outperforms."
- **Mechanism-level attribution.** "PGVA attention shifts align with SEIR Jacobian coupling" beats "the model shows interpretable behavior."
- **"physics-guided" or "physics-embedded" once per paragraph maximum.** Don't let the paper's key adjective become wallpaper.

## Common Failures

| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| S2 redescribes architecture in detail | Repeating Methodology | Compress modules to one clause each; focus on what they achieve, not how |
| "innovatively integrates" | Self-evaluative adverb | Delete "innovatively" |
| "consistently outperforms" without numbers | Empty claim | Add specific margin and horizon |
| "exhibiting robust accuracy, stability, and interpretability" | Adjective laundry list without evidence mapping | Map each claim to a specific experiment; drop any without evidence |
| "In summary" or "To conclude" as paragraph opener | Redundant with section heading | Delete |
| No limitation acknowledgment | Missing boundary | Add specific, study-design-traceable limitation(s) |
| Limitation is "single-disease" or "single-dataset" | Invites dismissal of results | Frame as design choice with extension path, or use a more structural limitation |
| Future work is generic ("more datasets", "better performance") | Not grounded in this paper | Tie each direction to a specific module or experimental choice |
| "interpretability" claimed from mechanism validation | Overclaim | Use "mechanism validation" or "confirms X operates as designed" |
| Conclusion introduces new terminology | Surprise for reader | Remove; every term must have appeared earlier |
| More than two paragraphs | Bloated | Compress to two-paragraph structure |
| Framework name repeated in every sentence | Redundant | Use once in opening; use "the framework" or module names thereafter |
