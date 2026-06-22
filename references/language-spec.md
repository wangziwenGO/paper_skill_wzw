# Language Specification for Academic Paper Writing

This document encodes the user's language style requirements. Apply these rules at the sentence and paragraph level during every polishing pass.

## 1. Core Standards

### 1.1 Logic over rhetoric
Each paragraph must serve a clear argument task. After reading a paragraph, the reader should know a specific fact, mechanism, or relationship — not just "this problem is important" or "this method is complex." If a paragraph cannot answer a concrete question (e.g., "Why is the latent-state problem hard?"), it needs restructuring.

### 1.2 Accuracy over elegance
Avoid overclaiming. Replace:
- "comprehensively outperforms all baselines" → "reduces 30-day MSE by 9.1% over the best comparator on a 51-region COVID-19 dataset"
- "solves the gradient conflict problem" → "addresses the conflict problem by embedding physical structure into the attention mechanism"
- "proves the method's universality" → "demonstrates the method's effectiveness on the evaluated benchmarks"

Use modest verbs: **address, tackle, target, aim** — not solve, eliminate, prove (unless you have a formal proof).

### 1.3 Concise without omitting key logic
Delete words that carry no information. Keep every causal link, assumption, and boundary. The reader needs to know where a conclusion comes from and what limits it.

## 2. Prohibited Patterns

### 2.1 No parenthetical explanations after complete sentences
**Wrong:** "We propose a closed calibration loop. (This loop maps inferred states back to observable quantities and compares them with a Huber loss.)"

**Right:** "We propose a closed calibration loop that maps inferred states back to observable quantities and compares them with a Huber loss."

Parentheses are allowed only for: acronyms on first use, variable ranges, equation numbers, and very short supplements.

### 2.2 No noun-phrase paragraph openings
**Wrong:** "Latent-state reconstruction. The model infers SEIR compartments from partial observations."

**Right:** "The model addresses the latent-state problem by inferring SEIR compartments from partial observations."

Every paragraph must open with a complete subject-verb structure.

### 2.3 No mechanical "First... Second... Third..." enumeration
This is allowed in explicit contribution lists or chapter-outline paragraphs, but must not become the default paragraph organization. Use causal connectors instead: "therefore", "in contrast", "this limitation motivates...", "the consequence is...".

### 2.4 No empty intensifiers
Avoid these without supporting evidence:
- "very important", "significantly improves", "fully demonstrates", "clearly superior", "effectively solves"

Instead, give the number, mechanism, or phenomenon directly.

### 2.5 No noun-stacking compound words
Avoid piling 3+ hyphenated nouns in a row:
- **Wrong:** "observation-recovery closed-loop", "Huber-loss calibration", "dual-path gated-evolution mechanism"
- **Right:** "a closed calibration loop that maps inferred states back to observable quantities"

Fixed technical terms (e.g., "Physics-Informed Neural Network", "self-attention") are acceptable. The test: if a phrase requires the reader to backtrack to understand which word modifies which, rewrite it.

### 2.6 No em-dashes
In LaTeX, do not use `---` (em-dash) as prose punctuation. Rewrite with commas, periods, or shorter sentences.

## 3. Paragraph Rules

### 3.1 One paragraph, one argument task
A paragraph should not simultaneously explain background, method, experiment, limitation, and outlook. All sentences within a paragraph serve the same thesis.

### 3.2 Old information introduces new information
Each sentence picks up a concept from the previous sentence and extends it. Do not suddenly jump to a new term, metric, or conclusion without bridging.

### 3.3 Define concepts once, use consistently
Once a term is introduced, never substitute it with a synonym for variety. The same concept must carry the same name throughout the paper.

### 3.4 Conclusions must carry boundaries
Every experimental conclusion must state its scope: on what dataset, under what conditions, compared against what. Never write bare claims like "our method achieves superior performance."

## 4. Self-Check Checklist

After polishing each paragraph, verify:
- [ ] Does this paragraph express only one main argument?
- [ ] Is the conclusion supported by data, equations, experiments, or citations?
- [ ] Are there parenthetical explanations after complete sentences?
- [ ] Are there isolated noun-phrase paragraph openings?
- [ ] Is there mechanical "First... Second... Third..." enumeration?
- [ ] Are there empty intensifiers or marketing verbs?
- [ ] Are there 3+ hyphenated noun compounds?
- [ ] Are key terms consistent with the rest of the paper?
- [ ] Does the conclusion state its scope and boundaries?
- [ ] Can any words be deleted without losing information?
- [ ] Can a reviewer understand the logic without guessing?
