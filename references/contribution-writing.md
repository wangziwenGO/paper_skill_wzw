# Contribution Writing Principles

## The Core Rule

**Top venues frame contributions as "problem statement + mechanism concept", not "module description."**

The reader of your contributions list should learn what problems you solved and what conceptual mechanisms enabled the solutions. They should NOT learn implementation details — those belong in Methodology.

## The Right Pattern

```
"We address [PROBLEM] by [MECHANISM CONCEPT] (Section X)."
```

Each contribution answers:
1. **What problem** did you solve? (should echo a challenge named in the introduction)
2. **What mechanism** enables the solution? (conceptual, not implementational)
3. **Where is the evidence?** (section reference)

## What Belongs in Contributions vs. Methodology

| Belongs in Contributions | Belongs in Methodology |
|--------------------------|------------------------|
| "reconstructing SEIR compartments from partial observations" | "a softmax-weighted MobilityAggregator fuses 7 mobility variables into a scalar" |
| "a closed validation loop that compares recovered observables against ground truth" | "L_obs uses Huber loss with δ=1.0" |
| "embedding SEIR dynamical structure as a multiplicative Jacobian bias" | "B_phys(t) = σ(B_prior + ΔB(r_t, ξ))" |
| "variate-level cell states that evolve under dual constraints" | "f_v = σ(W_f [h̄_v; c_v] + b_f)" |
| "reduces 30-day MSE by 9.1% over the best comparator" | "trained for 40 epochs with batch_size=32, lr=1e-4" |

## What NOT to Do

### Wrong (module-description style):
> "We propose PC-ISRN, which infers complete SEIR compartment states from only observed cases and deaths. A MobilityAggregator fuses multi-source mobility variables into a unified signal to enrich the inference, and an observation-recovery closed-loop with Huber-loss calibration validates the inferred states without requiring full SEIR residual penalties."

**Problems:** 52 words; names the module; describes implementation components (MobilityAggregator, Huber-loss); uses AI compound words ("observation-recovery closed-loop", "Huber-loss calibration").

### Right (problem-mechanism style):
> "We address the latent-state problem by reconstructing SEIR compartment states from partial epidemic observations and calibrating the reconstruction against observable quantities through a closed validation loop (Section 3.1)."

**Why it works:** 29 words; states the problem directly; describes the mechanism concept without implementation details; points to evidence.

## Examples from Top Venues

**iTransformer (ICLR 2024 Spotlight):**
> "We reflect on the architecture of Transformer and refine that the competent capability of native Transformer components on multivariate time series is underexplored."
> "We propose iTransformer that regards independent time series as tokens to capture multivariate correlations by self-attention..."

Note: They say "regards series as tokens, captures correlations" (mechanism concept), not "uses an embedding layer with d_model=512 followed by multi-head attention with 8 heads" (implementation).

**PatchTST (ICLR 2023):**
> "Patching: ...enhance the locality and capture comprehensive semantic information that is not available in point-level by aggregating time steps into subseries-level patches."
> "Channel-independence: ...each input token only contains information from a single channel."

Note: Both are stated as design principles (mechanism concepts), not as module specifications.

## Verbs to Use

| Good (mechanism verbs) | Avoid (module verbs) |
|------------------------|----------------------|
| address, identify, formulate, introduce | propose Module X, design Module Y |
| reconstruct, calibrate, embed, constrain | implement, build, construct |
| demonstrate, validate, confirm | show (when the evidence is weak) |

## Structure Checklist

For each contribution bullet, verify:
- [ ] States a problem or gap (not just "we built X")
- [ ] Describes the mechanism concept, not implementation
- [ ] ≤2 sentences, ≤35 words
- [ ] No implementation details (specific layers, loss functions, hyperparameters)
- [ ] No em-dashes
- [ ] No AI compound words (3+ hyphenated nouns)
- [ ] References the section where evidence lives
- [ ] Does NOT repeat P4 descriptions verbatim
