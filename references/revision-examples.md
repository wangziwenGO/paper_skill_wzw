# Revision Examples

Concrete before/after pairs from the ITCS-PINN Introduction revision. Use these as reference when the user asks for similar fixes.

## Example 1: P1 Opening — Textbook → Problem-Driven

**Before (textbook opening):**
> "Infectious diseases have long been one of the threats that humanity must face. With the acceleration of globalization and population mobility, the frequency and scale of infectious disease outbreaks are continuously increasing."

**Why it fails:** Reads like a textbook or review article. The reader (reviewer) doesn't know what this paper is about after two sentences.

**After (problem-driven opening):**
> "During an outbreak, public health agencies must decide where to send resources and when to intervene, decisions whose consequences the COVID-19 pandemic made visible at global scale."

**Why it works:** Opens with a concrete decision need. COVID-19 serves as motivation at the beginning, not as a trailing clause. The reader immediately understands the applied context.

---

## Example 2: P2 Opening — Overly Elegant → Direct

**Before:**
> "The field has witnessed a productive tension between mechanistic fidelity and data-driven flexibility..."

**After:**
> "Existing methods each address part of the problem but leave its core unresolved."

**Why it works:** Direct, plain, no metaphor. States the paragraph's thesis in one sentence.

---

## Example 3: AI Compound Words → Natural Language

**Before:**
> "...using aggregated mobility signals to enrich the inference and an observation-recovery closed-loop with Huber-loss calibration to validate it."

**After:**
> "...using aggregated mobility signals to enrich the inference, and validates the result through a closed calibration loop that maps the inferred states back to observable quantities and compares them with a Huber loss."

**Why it works:** Three hyphenated compound words ("observation-recovery", "closed-loop", "Huber-loss") were broken into natural clauses with subject-verb structure. The mechanism is clearer, not more complex.

---

## Example 4: Contributions — Module Description → Problem-Mechanism

**Before (module description style, 166 words total):**
> "- We propose PC-ISRN, which infers complete SEIR compartment states from only observed cases and deaths. A MobilityAggregator fuses multi-source mobility variables into a unified signal to enrich the inference, and an observation-recovery closed-loop with Huber-loss calibration validates the inferred states without requiring full SEIR residual penalties.
> - We design PGVA, which computes a Jacobian bias from the inferred SEIR states and multiplicatively fuses it with data-driven attention weights, embedding dynamical coupling structure directly into the attention calculation as in-process guidance rather than post-hoc loss regularization.
> - We introduce PICU, which maintains variate-level long-term memory through dual-path gated evolution---a data-driven path (LSTM-style gates) and a physics-correction path (SEIR manifold constraint)---balanced by a learnable fusion gate that we show converges to higher values for epidemic-critical variables."

**Problems:**
- Restates P4 module descriptions (70-80% semantic overlap)
- Contains implementation details: MobilityAggregator, Huber loss, LSTM gates, Jacobian formula
- C3 uses em-dashes
- C1 uses AI compound words ("observation-recovery closed-loop", "Huber-loss calibration")
- "We propose/design/introduce Module X" pattern

**After (problem-mechanism style, 121 words total):**
> "- We address the latent-state problem by reconstructing SEIR compartment states from partial epidemic observations and calibrating the reconstruction against observable quantities through a closed validation loop (Section 3.1).
> - We address the conflict problem by embedding SEIR dynamical structure into the attention mechanism as a multiplicative Jacobian bias, providing physical guidance without introducing a competing loss term (Section 3.2).
> - We address the memory problem by introducing variate-level cell states that evolve under dual physical and data-driven constraints, preventing forecast drift at long horizons (Section 3.3).
> - We evaluate ITCS-PINN on a 51-region U.S. COVID-19 dataset spanning 13 variables and 570 days. The model reduces 30-day MSE by 9.1%--11.0% over the best comparator, and ablation studies confirm that each physics module contributes independently (Section 4)."

**Why it works:**
- Each bullet directly echoes a challenge from P3 (latent-state → conflict → memory)
- Mechanism concepts, not implementation details
- No em-dashes, no AI compound words
- Section references point to evidence
- 27% word reduction (166 → 121)

---

## Example 5: Paper Organization — Verbose → Minimal

**Before (45 words):**
> "The remainder of this paper is organized as follows. Section 2 reviews related work on epidemic forecasting, deep time-series models, and physics-informed learning. Section 3 details the ITCS-PINN methodology, including the PC-ISRN, PGVA, and PICU modules. Section 4 presents experimental results, comparative evaluations, and ablation studies. Section 5 concludes with a discussion of limitations and future directions."

**After (25 words):**
> "The remainder of this paper is organized as follows. Section 2 reviews related work. Section 3 describes the proposed methodology. Section 4 presents experimental results and ablation studies. Section 5 concludes with limitations and future directions."

**Why it works:** Removes topic enumeration in Related Work (the section title already says "Related Work"), removes module name repetition (already mentioned in P4 and contributions), removes filler ("a discussion of", "comparative evaluations").
