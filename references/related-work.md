# Related Work Section Structure

This document defines the canonical structure for the Related Work section of an algorithmic/methods paper. Related Work is not a longer version of the Introduction's literature survey — it is a thematic classification of prior work that positions the paper within the broader research landscape.

## Core Job

Related Work must:
- Organize prior work into clear thematic subsections (not a chronological list)
- For each theme, describe what has been done and what remains unresolved
- End with a gap summary that naturally motivates the next section (Methodology)
- **Never** end with "Therefore, this study proposes..." — that belongs in the Introduction

## Key Distinction from Introduction

| Introduction P2 | Related Work |
|-----------------|--------------|
| Quick 3-family assessment to establish gap | Thematic subsections with detailed coverage |
| ~100 words | Several paragraphs |
| One paragraph, minimal citations | Multiple subsections, comprehensive citations |
| Purpose: make the reader need the paper | Purpose: show the reader you know the field |

Related Work must NOT repeat Introduction P2's argument structure. If both sections cover the same three families in the same order, delete Introduction P2 or restructure Related Work to provide new information.

## Recommended Structure

Three thematic subsections, each with a clear job:

### Subsection 1: Domain-Specific Methods
The methods traditionally used in the paper's application domain. For epidemic forecasting: compartmental models (SIR, SEIR) and statistical methods (ARIMA).

**Job:** Establish that classical approaches have known structural limitations.

**Rules:**
- Start with the classic methods and their strengths
- State the limitation clearly: "The strength of these approaches is also their limitation..."
- The limitation should be structural, not just performance-based
- Cite 2-4 representative works

### Subsection 2: General-Purpose ML/DL Methods
The broader ML methods applied to this domain. For time-series/epidemic: LSTM, Transformer variants, Neural ODEs.

**Job:** Show that flexible ML methods solve the rigidity problem but create a new one (lack of physical constraints).

**Rules:**
- Progress from simpler to more complex architectures (LSTM → Transformer → Neural ODE)
- Each method gets one clause or sentence, not a full paragraph
- End the subsection with a unified limitation statement that applies to ALL methods covered
- Cite 5-8 representative works
- Title should be simple (e.g., "Data-Driven Deep Learning Methods"), not a list of sub-topics

### Subsection 3: Methods That Bridge Physics and Data
PINNs and architecture-based physics embedding. This is the most important subsection — it sets up the paper's core methodological distinction.

**Job:** Show that (a) loss-based physics injection has a structural flaw (gradient conflict), and (b) architecture-based physics embedding solves this flaw but has not been explored in this domain.

**Rules:**
- First half: describe PINN loss-based approach + its gradient conflict limitation
- Second half: describe architecture-based approach (e.g., HNN) + note its absence from the target domain
- The transition between halves should be a clear pivot: "A different strategy..."
- End with: "In [domain], however, the architecture-based strategy remains largely unexplored."
- One paragraph (merged), not two separate paragraphs
- Cite 4-6 representative works

## Gap Summary

The closing paragraph (after the last subsection) serves as the section's conclusion:

**Job:** State what is missing from the literature, using language that directly prefigures the paper's contribution without naming it.

**Rules:**
- Name the lines of work that have progressed in parallel
- State what a unified framework would need to combine
- End with "...has not yet been developed" or equivalent
- Do NOT say "Therefore, this study proposes..." or "In this paper, we..."
- Do NOT name the paper's modules or methods
- The reader should naturally expect the next section (Methodology) to fill this gap

**Pattern:**
> "Taken together, these lines of work, [A], [B], and [C], have progressed largely in parallel. A unified framework that combines [strength A], [strength B], and [strength C], has not yet been developed for [domain]."

## Common Failures

| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| Ends with "Therefore, this study proposes..." | Thesis statement in Related Work | Delete; replace with gap summary |
| Three undifferentiated blob paragraphs | No subsection structure | Add `\subsection{}` headings |
| Repeats Introduction P2 argument structure | Redundancy across sections | Restructure Related Work thematically |
| "more and more scholars have begun to use" | Informal, wordy | "Recurrent architectures such as LSTM..." |
| "revolutionary", "extremely strong", "good results" | Empty intensifiers | Remove or replace with specifics |
| "hoping to provide new ideas" | Too tentative | These are gap summary words, not method claims |
| Each method gets its own paragraph | Bloated, textbook-like | Group by theme; one clause per method |
| No architecture-based physics coverage | Missing key sub-area | Add HNN or equivalent as counterpoint to PINN |
| Gap summary names the paper's modules | Leaking method details | Keep gap abstract: name the capability needed, not the module name |

## Language Rules (in addition to language-spec.md)

- Method names as adjectives, not subjects: "PatchTST introduced patching" not "The PatchTST model was proposed by..."
- Use semicolons to chain related method descriptions within one sentence
- The word "attempt" is acceptable for PINNs (they attempt to reconcile, but the conflict is structural)
- For the HNN pivot, "A different strategy" is cleaner than "In contrast, another approach..."
