# Experiments Section Structure

This document defines the experimental design philosophy and writing rules for the Experiments section of an algorithmic/methods paper. The core principle: **every claimed mechanism must be experimentally validated, beyond the standard benchmark-ablation-robustness triad.**

## Experimental Design Philosophy

### The Standard Three (Necessary but Not Sufficient)

Every experiments section must cover these three basics:

1. **Overall Comparison** — How does the full model compare to baselines on standard metrics?
2. **Ablation Study** — What does each component contribute? (With parameter compensation for fairness.)
3. **Robustness Analysis** — Does the model degrade gracefully under noise, missing data, or distribution shift?

### The Mechanism Layer (What Makes the Paper Convincing)

Beyond the standard three, every claimed mechanism in the Methodology section must have a corresponding validation experiment. The rule: **if you named a module, you must validate what it actually does.**

For a paper with three modules (PC-ISRN, PGVA, PICU), the mechanism layer looks like:

| Module | Claim | Validation Experiment | Key Question |
|--------|-------|----------------------|--------------|
| PC-ISRN | Infers SEIR states from partial obs | Observation recovery scatter + variant ablation | Can inferred states reconstruct observed quantities? |
| PGVA | Jacobian bias shapes attention toward SEIR-coupled pairs | ΔAttention vs coupling scatter + w/ vs w/o comparison | Does B_phys actively change attention in the SEIR-predicted direction? |
| PICU | Dual-path cell update stabilizes long-range memory | λ evolution + correction magnitude + coupling structure | Does the physics path learn structured corrections? |

Plus one cross-cutting validation:
| Core Claim | Architecture > loss-based physics | Training curve comparison with same backbone | Does embedding beat penalizing? |

### The Design Rule

For each module M introduced in Methodology, ask:
1. **What does M claim to do?** (stated in Methodology)
2. **How can we test whether M actually does it?** (design a controlled comparison)
3. **What would failure look like?** (the control condition)
4. **What metric captures success vs failure?** (quantitative evidence)

If you cannot design a controlled experiment for a module, the module's claim may be unfalsifiable — weaken the claim or restructure the module description.

## Section Structure (Mandatory Order)

```
\subsection{Experimental Setup}
  - Dataset (source, scale, variable taxonomy, preprocessing)
  - Metrics (formulas for all metrics used, including any non-standard ones like R²)
  - Baselines (categories, optimal hyperparameters, fair comparison measures)

\subsection{Comparative Study}
  - Table 1: overall metrics across all horizons
  - Trajectory visualization (if applicable)
  - Analysis organized by horizon or by baseline category, not both mixed

\subsection{Ablation Study}
  - Table 2: component ablation with parameter compensation
  - Analysis: per-component degradation pattern → what each component uniquely provides

\subsection{[Optional: Physics] Mechanism Validation}
  \subsubsection{Module 1 Mechanism}  ← one experiment per module
  \subsubsection{Module 2 Mechanism}
  \subsubsection{Module 3 Mechanism}

\subsection{[Optional: Core Claim Validation]}
  - Head-to-head comparison of the paper's central design choice

\subsection{Robustness Analysis}
  - Noise stability + missing-data resilience

[Parameter sensitivity — as separate table or integrated into relevant subsections]
```

### Section Order Logic

The order follows the reader's question sequence:
1. "What did you test and against whom?" → Experimental Setup
2. "Does it work overall?" → Comparative Study
3. "Which parts matter?" → Ablation Study
4. "Do the claimed mechanisms actually operate as described?" → Mechanism Validation
5. "Does the central design choice beat the alternative?" → Core Claim Validation
6. "Does it break gracefully?" → Robustness

## Writing Rules

### Visualization Description Pattern (Observation → Mechanism → Innovation)

Every figure/table description must follow a three-part structure, kept to 3-5 sentences:

```
[Observation]   As shown in Fig. Xa, [specific phenomenon + quantitative numbers].
[Mechanism]     This [pattern/improvement] results from [specific module operation, not a vague "physical constraints"].
[Innovation]    The finding confirms that [specific innovation] provides [specific benefit] that [simpler alternative] cannot offer.
```

**Wrong (old pattern):** "ITCS-PINN significantly outperforms baselines, demonstrating superior prediction accuracy. The model maintains physical consistency without phase lags."

**Right (new pattern):** "ITCS-PINN achieves MSE 0.422 at the 30-day horizon, compared with iTransformer (0.464) and PatchTST (0.474). The gap widens with horizon because PICU dual-path cell-state evolution constrains error accumulation across time steps. Pure data-driven recurrence lacks this dynamics-informed stabilization and accumulates phase lag through iterative prediction."

### Language Rules

- **Numbers over adjectives.** Replace "significantly outperforms" with "reduces MSE by 9.1%". Replace "highly consistent" with "maximum divergence below 3%".
- **"optimal" not "recommended"** hyperparameters. "Recommended" implies using defaults; "optimal" implies tuning for fair comparison.
- **Define metrics before use.** If using R², Huber loss, cross-correlation, or any non-standard metric, give the formula on first use.
- **No "simulated"** if results come from real data. "Simulated" is only acceptable for describing test conditions (e.g., "simulating burst missingness by zeroing weekend observations").
- **No "blind curve fitting"** or other derogatory characterizations of baseline methods.
- **Modest verbs:** "indicates", "suggests", "confirms", "supports" — not "proves", "demonstrates conclusively".

### Table and Figure Mechanics

- **Single-column tables (5+ columns):** wrap in `\resizebox{\columnwidth}{!}{...}` to prevent overflow.
- **Multi-panel figures:** each subfigure must have independent evidentiary value. Do not stack panels just to fill space.
- **Redundant figures:** if a figure restates the same information as a table (e.g., bar chart of Table 1, radar chart of Table 2), delete it. One representation per result.
- **Figure folder:** use a unified `figs/` directory with `fig{N}_sub{M}.pdf` naming.
- **Subfigure width:** for N-panel rows, use `0.<floor(100/N)-2>\textwidth` (e.g., 0.32 for 3 panels, 0.48 for 2).

### Paragraph Structure

- **One analysis dimension per paragraph.** A paragraph analyzing 7-day results should not also analyze 30-day results and interpret ablation findings.
- **Ablation analysis: causal chain, not laundry list.** For each removed component: (a) what changed in the numbers, (b) what pattern this reveals about the component's role, (c) why this role matters. Do not list all five variants with one sentence each.
- **Comparative Study: organize by message, not by table row.** Group baselines by what they reveal (e.g., "data-driven methods degrade with horizon" vs "physics-informed methods are stable but less accurate").

## Common Failures

| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| "significantly outperforms" without numbers | Empty intensifier | Replace with specific metric and margin |
| Bar chart restates Table 1 | Redundant figure | Delete the figure; reference the table |
| Radar chart duplicates Table 2 | Redundant figure | Delete; describe ablation patterns in prose |
| Baselines paragraph as orphan (no subsection) | Missing Experimental Setup | Create `\subsection{Experimental Setup}` containing dataset, metrics, baselines |
| One giant paragraph for entire Comparative Study | No logical segmentation | Split by horizon or baseline category |
| "recommended hyperparameters" | Weakens fairness claim | Use "optimal hyperparameters" |
| Attention heatmap shown without control condition | Description, not validation | Add w/o PGVA control; show what changes |
| "proving that X plays an irreplaceable role" | Overclaiming | "indicating that X contributes to Y" |
| No mechanism validation experiments | Paper claims mechanisms but doesn't test them | Design one controlled experiment per module |
| Mechanism described in prose but no controlled A/B | Self-report, not evidence | Include controlled variant (e.g., w/o physics bias, λ=0) |
| R² or other metric used without definition | Reader doesn't know what "good" means | Give formula and interpretation on first use |
| "blind curve fitting" or derogatory baseline language | Unscholarly tone | Describe limitation neutrally |
| Single-column table overflows column width | Layout break | Wrap tabular in `\resizebox{\columnwidth}{!}{...}` |
| "Fig. X illustrates..." followed by no quantitative takeaway | Figure described but not analyzed | State the specific number, comparison, or pattern the reader should see |
| Phenomenon described but not linked to innovation | Observation without attribution | End each figure paragraph with: which module/mechanism explains this |
| Multi-panel figure where one panel has no unique evidence | Filler panel | Remove or merge |
| Text says "simulated" but data is real | Misleading method description | Reserve "simulated" for test conditions, not data provenance |
