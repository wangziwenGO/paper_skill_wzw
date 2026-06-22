# Methodology Section Structure

This document defines the canonical structure and rules for the Methodology section of an algorithmic/methods paper. Methodology must be specific, complete, and reproducible — another group should be able to re-implement from the description alone.

## Section Order (Mandatory)

```
\subsection{Problem Formulation}       ← definitions first
\subsection{Framework Overview}        ← architecture at a glance
\subsection{Module 1 (PC-ISRN)}       ← detailed modules
\subsection{Module 2 (PGVA)}
\subsection{Module 3 (PICU)}
\subsection{Training Objective}        ← loss function
```

The order is non-negotiable: the reader must know what the variables are and what SEIR dynamics govern the problem BEFORE seeing the architecture. Otherwise, reaching Mobility Aggregation and seeing "seven mobility variables" with no prior definition causes confusion.

## Chapter Organizational Sentence

At the very start of the section (before any subsection), include a single sentence that previews the chapter structure. Example pattern:

> "This section first defines the forecasting problem and the SEIR dynamical system that governs epidemic transmission. It then presents the ITCS-PINN framework architecture and details its three physics-embedded modules: PC-ISRN for implicit state reconstruction, PGVA for Jacobian-guided variate attention, and PICU for physics-informed cell state evolution. The section concludes with the training objective."

## Problem Formulation

### Required elements (in order):
1. **Forecasting problem** — X ∈ ℝ^{T×V}, Y ∈ ℝ^{τ×V}, learning objective f_θ
2. **Variable taxonomy** — all variables categorized (epidemic / mobility / healthcare) with counts
3. **SEIR dynamics** — the full ODE system with ALL four equations, parameters defined, and a CITATION establishing it as well-known (not the authors' invention)
4. **The latent-state gap** — explicitly state: equations need S,E,I,R but surveillance only gives cases/deaths → this is why PC-ISRN exists

### Rules:
- Variable names (v_c, v_d) must be defined here, not introduced mid-module
- The SEIR differential equations must appear BEFORE any module description
- Include a citation (e.g., \cite{huang2025infectious}) to establish SEIR as prior art
- The final sentence should bridge: "This is the latent-state problem that PC-ISRN addresses."

## Framework Overview

One paragraph after Problem Formulation, accompanied by the architecture figure. Must:
- State the backbone (inverted Transformer)
- List all three modules by full name and one-line purpose
- Mention temporal encoding and output projection
- End with a transition: "The following subsections detail the PC-ISRN, PGVA, and PICU modules."

### Rules:
- **No bullet points or itemize lists** — use flowing prose
- Module descriptions at mechanism level, not implementation level
- The figure caption must name all three modules, not just two

## Module Subsections

### General rules for all modules:
- Open with one sentence stating what the module does and why
- **Do not** open with "Traditional methods do X... In contrast, PINNs do Y..." — that's Introduction material
- **Do not** end with "Through [Module], ITCS-PINN achieves..." — AI signature closing sentence
- **No hard-coded implementation numbers** — use symbolic dimensions (d_h, d_model, V) not magic numbers (32, 512)
- Cross-reference earlier sections to avoid repetition (e.g., "as defined in Problem Formulation")
- Each subsubsection should have a clear, descriptive name

### PC-ISRN specific:
Must include FOUR subsubsections:
1. **Mobility Aggregation** — 7 variables → softmax-weighted sum → mobility_strength
2. **Observed Feature Extraction** — cases and deaths normalized from hidden state
3. **Latent State Inference** — MLP from [c_t, d_t, m_t] → [S,E,I,R], dimensions as (2+m)×d_h and d_h×4
4. **Observation Recovery and Calibration** — cases_hat = k_c·σ·E, deaths_hat = k_d·μ·I, Huber loss, label the equations

### PGVA specific:
Must include THREE subsubsections:
1. **Cell-State-Modulated Projections** — NOT "Physics-Aware Projections" (the physics is in the bias, not the projection)
2. **Jacobian-Guided Physics Bias** — show the 4×4 Jacobian as **symbolic partial derivatives** (∂(dS/dt)/∂S, etc.), NOT as computed values (-βI/N, etc.). Then explain how numerical values are computed at each step.
3. **Physics-Guided Attention Fusion** — multiplicative fusion formula

### PICU specific:
- Data path: one compact equation for the LSTM-style update (do not expand all three gates into separate equations)
- Physics path: two-layer MLP, explain that it does NOT impose a separate SEIR residual penalty. Instead, it is shaped indirectly through L_obs via the recovery bottleneck. Explicitly contrast with traditional PINN gradient conflict.
- Fusion gate λ: learnable balance, note empirical behavior (converges higher for epidemic variables)

## Training Objective

### Critical: L_pred + λ_obs·L_obs, NOT L_pred + η·L_phys

The code implements observation recovery via Huber loss, NOT a full SEIR ODE residual. The paper MUST match the code:
- `L_total = L_pred + λ_obs * L_obs` ✓
- `L_total = L_pred + η * L_phys` (with SEIR residual) ✗ — code does NOT implement this

The L_obs description should be brief (1 sentence) and cross-reference earlier detailed explanations in PC-ISRN and PICU. Do not explain the same mechanism three times.

## Common Failures

| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| Bullet-point model overview | AI-flavored formatting | Rewrite as flowing prose paragraph |
| `\mathbf{W}_1 \in \mathbb{R}^{3 \times 32}` | Hard-coded implementation numbers | Use symbolic: `\mathbb{R}^{(2+m) \times d_h}` |
| "Physics-Aware Projections" | Misleading name — physics isn't in projections | Rename: "Cell-State-Modulated Projections" |
| Jacobian shows computed values (-βI/N) | Implementation details in method description | Show symbolic partial derivatives (∂/∂S·dS/dt) |
| "Through X, ITCS-PINN achieves Y" | AI closing sentence | Delete; let the mechanism speak for itself |
| "Traditional attention mechanisms...In contrast, PINNs..." | Repeating Introduction argument in Methodology | Delete; start directly with what the module does |
| `L_total = L_pred + η·L_phys` | Code doesn't implement this | Must be `L_pred + λ_obs·L_obs` with Huber |
| ISRN (not PC-ISRN) | Naming inconsistency with Introduction | Use PC-ISRN throughout |
| Missing MobilityAggregator subsection | Key innovation not described | Add as subsubsection in PC-ISRN |
| Missing Observation Recovery subsection | Key innovation not described | Add cases_hat/deaths_hat + Huber loss |
| No Problem Formulation before modules | Reader doesn't know what variables exist | Add Problem Formulation as first subsection |
| No SEIR equations in Problem Formulation | Reader doesn't understand why we infer S,E,I,R | Show full ODE system with citation |
| No chapter organizational sentence | Section jumps directly into first subsection | Add one sentence previewing section structure |
| SEIR equations presented as authors' own | Reviewers think SEIR is invented here | Add citation establishing it as well-known |
