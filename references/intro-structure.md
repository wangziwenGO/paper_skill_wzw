# Introduction Paragraph Structure

This document defines the canonical paragraph structure for an algorithmic/methods paper introduction. Each paragraph has exactly one job. The structure follows a **scene → tension → reveal → consequence** arc.

## Paragraph Map

```
P1: Problem-driven opening (scene → tension)
P2: Existing methods and their limitations
P3: Three named challenges (no solutions here)
P4: Proposed solution (one module per challenge)
Contributions: Problem-mechanism bullet list
Paper Organization: Minimal signposting
```

## P1 — Problem-Driven Opening

**Job:** Make the reader understand why this problem matters, right now, in the real world.

**Rules:**
- Open with a concrete decision need, not textbook background. "During an outbreak, public health agencies must decide where to send resources..." beats "Infectious diseases have long threatened humanity..."
- Use a real-world event (e.g., COVID-19) as motivation at the **beginning**, not as a trailing clause
- State what data agencies can observe and what they cannot — the gap between visible outcomes and hidden drivers
- End with the forecasting challenge: "models must predict long-term trajectories without direct access to the variables that drive them"
- No method names, no solution hints — P1 is pure problem

**Word target:** ~80 words

**Common failures:**
- Opening reads like a textbook or review
- COVID-19 mentioned as an afterthought instead of opening motivation
- Uses "structured reasons" or other abstract jargon instead of concrete mechanisms
- Too long — rambles about the general importance of epidemic forecasting

## P2 — Existing Methods and Their Limitations

**Job:** Concisely show that each existing approach addresses part of the problem but leaves the core unresolved.

**Rules:**
- Open with a direct statement: "Existing methods each address part of the problem but leave its core unresolved."
- Three families, each given one structural limitation:
  1. **Compartmental models (SIR/SEIR) + statistical (ARIMA):** physically interpretable but structurally rigid — cannot incorporate exogenous variables
  2. **Deep learning (LSTM/Transformer):** flexible but physically unconstrained — reliability degrades at long horizons
  3. **PINNs:** try to combine both but create gradient conflict — loss-based physics penalty competes with data fitting
- End with the common limitation: ALL three depend on internal compartmental states that are not observable in real-world surveillance
- No solution previews, no "our method" mentions

**Word target:** ~100 words

**Common failures:**
- Too much detail on how each method works (belongs in Related Work)
- Marketing language about deep learning ("revolutionary", "powerful")
- Missing the common limitation that unites all three families

## P3 — Three Named Challenges

**Job:** Crystalize the limitations from P2 into three clearly named, distinct challenges. This paragraph is the hinge of the introduction.

**Rules:**
- Open with: "Taken together, these limitations point to three challenges that an effective epidemic forecasting framework must address."
- Name and define each challenge in one sentence:
  1. **Latent-state problem:** compartmental variables not observable in real-world data
  2. **Conflict problem:** loss-based physics injection creates multi-objective gradient competition
  3. **Memory problem:** without physically constrained long-term state, forecasts drift
- No solution mentions — P3 is pure problem definition
- The three challenges must directly set up the three modules in P4

**Word target:** ~80 words

**Common failures:**
- Mixing problem statements with solution hints
- Challenges are vague ("the data problem") rather than precisely named
- Wrong number of challenges (must match number of modules)

## P4 — Proposed Solution

**Job:** Introduce ITCS-PINN and show how its three modules map 1:1 to the three challenges.

**Rules:**
- Open with: "We propose ITCS-PINN to address these three challenges within a single framework."
- State the backbone first: inverted Transformer design, one-sentence explanation
- Then three modules, each in one sentence, mapping to one challenge:
  - PC-ISRN → latent-state: mechanism-level description (infer + calibrate), NOT implementation (MobilityAggregator, Huber loss)
  - PGVA → conflict: mechanism-level description (embed structure into attention), NOT implementation (Jacobian formula, α parameter)
  - PICU → memory: mechanism-level description (cell states under dual constraints), NOT implementation (LSTM gates, λ gate)
- End with "The contributions of this work are:" to lead into the bullet list
- Mechanism descriptions should match the abstraction level of contributions

**Word target:** ~100 words

**Common failures:**
- Describing implementation details (MobilityAggregator, Huber loss, LSTM gates) that belong in Methodology
- Restating module names without explaining the mechanism concept
- Module descriptions are too long — they should be one sentence each

## Contributions

**Job:** Declare what problems were solved and what mechanisms enabled the solution. NOT a module description list.

**Rules:**
- Each bullet: "We address [Problem] by [Mechanism Concept] (Section X)."
- Three method contributions + one empirical contribution = 4 bullets
- Each bullet ≤2 sentences, no implementation details
- No em-dashes, no AI compound words
- Section references at the end of each bullet
- C4 must include concrete numbers (dataset scale, MSE reduction)

**Word target:** ~120 words total

**Common failures:**
- Restating P4 module descriptions verbatim
- Including implementation details (MobilityAggregator, Huber loss, LSTM gates)
- Using "We propose/design/introduce Module X, which does A, B, C" framing
- Missing section references

## Paper Organization

**Job:** Minimal signposting. Tell the reader where to find what.

**Rules:**
- "Section 2 reviews... Section 3 describes... Section 4 presents... Section 5 concludes..."
- ~25 words, no topic previews, no "including X, Y, and Z"
- Section 2: related work (no need to enumerate topics)
- Section 3: methodology (no need to list module names — already mentioned 3 times)
- Section 4: experiments + ablations
- Section 5: conclusion + limitations + future work

**Word target:** ~25 words

**Common failures:**
- Enumerating every topic covered in Related Work
- Listing module names again (PC-ISRN, PGVA, PICU)
- "a discussion of" — unnecessary filler
