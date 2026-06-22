---
name: wzw-PaperWriting
description: >
  Polish, restructure, and rewrite academic paper sections paragraph by paragraph.
  Currently covers Introduction, Related Work, Methodology, Experiments, and Conclusion
  sections. Encodes a specific writing methodology: application-driven problem opening,
  three-challenge structure, problem-mechanism contribution framing, thematic Related
  Work with architecture-based physics gap, Methodology with Problem-Formulation-first
  structure and symbolic notation, Experiments with mechanism-validation design
  philosophy (every claimed module must be experimentally validated), Conclusion with
  evidence-anchored contribution and limitation-grounded future work, and strict
  language rules (no em-dashes, no AI compound words, no parenthetical explanations,
  no empty intensifiers, no hard-coded dimensions).
  Use this skill whenever the user asks to polish, revise, rewrite, or improve an
  Introduction, Related Work, Methodology, Experiments, or Conclusion section. Also
  trigger on Chinese phrasings like 引言润色, 相关工作, 文献综述, 方法章节, 第三章,
  模型描述, 公式推导, 实验章节, 第四章, 实验设计, 实验分析, 结论, 第五章, 总结,
  or when the user mentions working on paper sections with paragraph-level feedback.
  This skill grows chapter by chapter as the user completes each section.
---

# Paper Writing Skill (Chapter-by-Chapter)

This skill provides structured workflows for polishing academic paper sections. It encodes the writing methodology developed through iterative revision of an ICLR/NeurIPS-style machine learning paper. Currently covers: Introduction, Related Work, Methodology, Experiments, Conclusion.

## When to Use This Skill

Invoke this skill when the user:
- Asks to polish, revise, or rewrite an Introduction, Related Work, Methodology, Experiments, or Conclusion section
- Wants paragraph-by-paragraph or subsection-by-subsection feedback
- Needs to restructure a section's logical flow
- Wants to rewrite contribution bullets, loss functions, experiment descriptions, or conclusion statements
- Needs to design mechanism-validation experiments for claimed modules
- Needs to audit a conclusion for overclaims or missing limitations
- Asks about paper writing in Chinese (引言润色, 相关工作修改, 文献综述, 方法章节, 第三章, 模型描述, 实验章节, 第四章, 实验设计, 实验分析, 结论, 第五章, 总结)

## Section Routing

When the user names a section, load the corresponding reference before polishing:

| User says | Load this reference |
|-----------|-------------------|
| Introduction, 引言, 第一章 | `references/intro-structure.md` + `references/contribution-writing.md` |
| Related Work, 相关工作, 文献综述, 第二章 | `references/related-work.md` |
| Methodology, 方法, 第三章, 模型 | `references/methodology.md` |
| Experiments, 实验, 第四章, 实验设计 | `references/experiments.md` |
| Conclusion, 结论, 第五章, 总结 | `references/conclusion.md` |
| Multiple sections or unclear | Load relevant references and ask which section |

Always load `references/language-spec.md` regardless of section — it applies everywhere.

## Core Philosophy

### Introduction
The Introduction's job is to **make the reader need the paper**. Every paragraph earns its place in a logical chain:

```
P1: Here is a real problem that matters right now.
P2: Existing methods each address part of it but leave the core unresolved.
P3: These limitations crystallize into N specific, named challenges.
P4: Our method addresses each challenge through a corresponding mechanism.
Contributions: What problems we solved, what mechanisms enabled the solution.
Paper Organization: Where to find the evidence.
```

### Related Work
Related Work's job is to **show the reader you know the field and that a gap exists**. It is NOT a longer version of Introduction P2:

```
Subsection 1: Domain-specific methods and their structural limitations.
Subsection 2: General ML/DL methods — flexible but physically unconstrained.
Subsection 3: Methods bridging physics and data — loss-based (flawed) vs architecture-based (unexplored in this domain).
Gap summary: These lines have progressed in parallel; a unified framework does not exist.
```

### Methodology
Methodology's job is to **describe the method so a peer could re-implement it**. The mandatory section order is:

```
Problem Formulation → Framework Overview → Module Details → Training Objective
```

Key rules: Problem Formulation first (define all variables and SEIR dynamics before any module), no AI bullet lists, no hard-coded dimensions (use d_h, not 32), L_pred + λ_obs·L_obs (not L_pred + η·L_phys), no "Through X, Y achieves Z" closings.

### Experiments
Experiments' job is to **validate every claimed mechanism, not just report benchmark numbers**. The mandatory design layers are:

```
Layer 1 (Standard):   Overall Comparison → Ablation → Robustness
Layer 2 (Mechanism):  One validation experiment per claimed module
Layer 3 (Core Claim): Head-to-head test of the paper's central design choice
```

Key rules: Every module named in Methodology must have a corresponding validation experiment. Each visualization follows Observation → Mechanism → Innovation (3-5 sentences, specific numbers, attribution to specific module operations). "optimal" not "recommended" hyperparameters. Define non-standard metrics (R², Huber loss) before use. No redundant figures that restate tables. Single-column tables use \resizebox for width. Figure naming: unified `figs/` folder with `fig{N}_sub{M}.pdf`.

### Conclusion
Conclusion's job is to **close the argument with evidence-anchored contribution, bounded scope, and grounded future work**. The mandatory structure is:

```
P1: Central contribution + key quantitative evidence + mechanism validation summary
P2: Limitations → future work (each direction grows directly from a stated limitation)
```

## Workflow

### Step 1: Load the References

Before polishing, determine which section the user is working on and load:

1. **Always:** `references/language-spec.md` — sentence-level and paragraph-level rules
2. **For Introduction:** `references/intro-structure.md` + `references/contribution-writing.md`
3. **For Related Work:** `references/related-work.md`
4. **For Methodology:** `references/methodology.md`
5. **For Experiments:** `references/experiments.md`
6. **For Conclusion:** `references/conclusion.md`

Read `references/revision-examples.md` only when the user's text resembles a documented failure pattern, or when you need concrete before/after pairs.

### Step 2: Diagnose Before Editing

For each paragraph the user wants to polish, identify the failure mode BEFORE proposing changes. Use this priority order from `references/intro-structure.md`:

1. **Wrong paragraph job** — e.g., P1 reads like a textbook, P3 mixes problems with solutions
2. **Missing logical link** — e.g., P2 doesn't connect to P3's challenges, P4 doesn't map modules to challenges
3. **Claim without evidence or boundary** — numbers without context, conclusions without scope
4. **Sentence-level clutter** — em-dashes, AI compound words, parenthetical explanations, empty intensifiers

State the diagnosis to the user before rewriting. If a paragraph's structural problem cannot be fixed without inventing content, flag it.

### Step 3: Polish Using the References

Apply rules in this order (matching the priority above):

1. **Paragraph structure** (from `intro-structure.md`): Does this paragraph do its one job? Is it in the right position?
2. **Argument logic**: Does each claim connect to the next? Can the reader follow without guessing?
3. **Language rules** (from `language-spec.md`): Remove prohibited patterns, apply the checklist.
4. **Word budget**: Compare against word targets in `intro-structure.md`. Trim if over target.

### Step 4: Verify

After rewriting, run the self-check checklist from `language-spec.md` (§4). Confirm:
- No em-dashes
- No AI compound words (3+ hyphenated nouns)
- No parenthetical explanations after complete sentences
- No empty intensifiers
- Each paragraph does exactly one job

## Key Principles (Always Apply)

These are non-negotiable. They encode the user's explicit preferences from multiple revision rounds.

### Language
- **Plain and direct.** No elegant metaphors. "Existing methods each address part of the problem but leave its core unresolved" beats "The field has witnessed a productive tension between mechanistic fidelity and data-driven flexibility."
- **Modest claims.** Use "address", "tackle", "target" — not "solve", "eliminate", "prove". Every conclusion must carry its boundary.
- **No em-dashes.** Rewrite with commas, periods, or shorter sentences.
- **No AI compound words.** If a phrase has 3+ hyphenated nouns in a row, break it into a clause with a subject and verb.

### Structure
- **Application-driven opening.** P1 starts with a real-world decision need, not textbook background. Use a concrete event (e.g., COVID-19) as motivation at the beginning.
- **P3 names challenges, P4 names solutions.** Never mix them. P3 is pure problem statement; P4 introduces the method.
- **Contributions ≠ module descriptions.** If a contribution bullet restates what P4 already said, delete it. Contributions declare what problems were solved and what mechanisms enabled the solution. Implementation details (specific layers, loss functions, hyperparameters) belong in Methodology.

### Paragraph logic
- **One paragraph, one job.** A paragraph should not simultaneously explain background, method, experiment, and limitation.
- **Old → new.** Each sentence picks up a concept from the previous sentence and extends it.
- **Define once, use consistently.** Never vary terminology for style.

## Interaction Pattern

When the user presents a paragraph for polishing:

1. **Read** the paragraph and identify which position it occupies (P1? P2? Contributions?).
2. **Diagnose** against `references/intro-structure.md` for that paragraph's job description.
3. **State the diagnosis** in 1-2 sentences before proposing changes.
4. **Propose a rewrite** that fixes structure first, then language.
5. **Show before/after** in a comparison table when the changes are substantial.

When the user gives feedback on a rewrite:
- If they point to a specific problem (e.g., "this is too wordy", "this sounds like AI"), fix that specific problem.
- If they say "this is good" or accept the revision, move on. Don't keep polishing.

## Common Failure Patterns (Quick Reference)

### Introduction
| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| P1 opens with "X has long been..." | Textbook opening | Start with a concrete decision need |
| P1 mentions COVID-19 at the end | Motivation misplaced | Move to sentence 1-2 |
| P2+P3+P4 all describe methods | P3 shouldn't contain solutions | Strip solutions from P3; name challenges only |
| "We propose Module X, which does A, B, C" | Module-description contribution | Rewrite as "We address [Problem] by [Mechanism] (Section)" |
| "observation-recovery closed-loop" | AI compound word | Break into a clause: "a closed loop that recovers observable quantities" |
| "significantly outperforms" without numbers | Empty intensifier | Replace with specific metric or remove |
| "Section 2 reviews X, Y, and Z..." | Bloated paper org | Trim to one clause per section |

### Related Work
| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| Ends with "Therefore, this study proposes..." | Thesis statement in wrong section | Delete; replace with gap summary |
| Three undifferentiated blob paragraphs | No subsection structure | Add `\subsection{}` headings |
| Repeats Introduction P2 structure | Redundancy across sections | Restructure thematically; don't repeat the same 3-family assessment |
| "more and more scholars have begun to use" | Informal, wordy | Use direct method descriptions |
| "revolutionary", "extremely strong", "good results" | Empty intensifiers | Remove or replace with specifics |
| No architecture-based physics coverage | Missing key counterpoint to PINN | Add HNN or equivalent architecture-based method |

### Methodology
| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| Bullet-point model overview (`\item \textbf{...}`) | AI-flavored formatting | Rewrite as flowing prose |
| `\mathbf{W}_1 \in \mathbb{R}^{3 \times 32}` | Hard-coded implementation number | Use symbolic: `\mathbb{R}^{(2+m) \times d_h}` |
| "Physics-Aware Projections" | Physics isn't in the projection layer | Rename: "Cell-State-Modulated Projections" |
| Jacobian shows computed values (-βI/N) | Implementation detail in method | Show symbolic partial derivatives |
| "Through X, ITCS-PINN achieves Y" | AI closing sentence | Delete |
| Module opens with "Traditional methods..." | Repeating Introduction | Start directly with what the module does |
| `L_total = L_pred + η·L_phys` | Code doesn't implement this | Must be `L_pred + λ_obs·L_obs` |
| ISRN (not PC-ISRN) | Naming inconsistency | Use PC-ISRN throughout |
| Missing MobilityAggregator / Observation Recovery | Key innovations not described | Add as subsubsections in PC-ISRN |
| No Problem Formulation before modules | Reader lacks variable definitions | Add as first subsection with SEIR ODEs |
| SEIR presented without citation | Looks like authors invented it | Add \cite to establish as prior art |
| No chapter organizational sentence | Jumps directly into first subsection | Add one-sentence structure preview |

### Experiments
| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| "significantly outperforms" without numbers | Empty intensifier | Replace with specific metric and margin |
| Bar chart or radar chart restates table data | Redundant figure | Delete the figure |
| Baselines paragraph as orphan (no subsection) | Missing Experimental Setup | Create `\subsection{Experimental Setup}` with dataset, metrics, baselines |
| One giant paragraph for entire Comparative Study | No logical segmentation | Split by horizon or baseline category |
| "recommended hyperparameters" | Weakens fairness claim | Use "optimal hyperparameters" |
| Attention heatmap without control condition | Description, not validation | Add w/o module control; show what changes |
| No mechanism-validation experiments | Claims mechanisms but doesn't test them | Design one controlled experiment per module |
| R² or other metric used without definition | Reader doesn't know what "good" means | Give formula and interpretation on first use |
| "blind curve fitting" or derogatory baseline language | Unscholarly tone | Describe limitation neutrally |
| Single-column table overflows column width | Layout break | Wrap tabular in `\resizebox{\columnwidth}{!}{...}` |
| Figure described but no quantitative takeaway | Figure described, not analyzed | State the specific number or pattern the reader should see |
| Phenomenon described but not linked to innovation | Observation without attribution | End each figure paragraph with: which module explains this |
| Text says "simulated" but results are from real data | Misleading | Reserve "simulated" for test conditions only |
| "proving that X plays an irreplaceable role" | Overclaiming | "indicating that X contributes to Y" |

### Conclusion
| Symptom | Diagnosis | Fix |
|---------|-----------|-----|
| S2 redescribes architecture in detail | Repeating Methodology | Compress modules to one clause each with purpose, not mechanism |
| "innovatively integrates", "remarkably", "powerfully" | Self-evaluative adverb | Delete |
| "consistently outperforms" without numbers | Empty claim | Add specific margin and horizon |
| "exhibiting robust accuracy, stability, and interpretability" | Adjective list without evidence mapping | Map each claim to a specific experiment; drop any without evidence |
| "In summary" or "To conclude" as paragraph opener | Redundant with section heading | Delete |
| No limitation acknowledgment | Missing scope boundary | Add specific, study-design-traceable limitation(s) |
| Limitation is "single-disease" or "single-dataset" | Invites dismissal | Frame as design choice with extension path, or use a more structural limitation |
| Future work is generic ("more datasets", "improve performance") | Not grounded in this paper | Tie each direction to a specific module or experimental choice |
| "interpretability" claimed from mechanism validation | Overclaim: mechanism validation ≠ interpretability | Use "mechanism validation" or "confirms X operates as designed" |
| Framework name repeated in every sentence | Redundant | Use once in opening sentence |
| More than two paragraphs | Bloated | Compress to two-paragraph structure |
