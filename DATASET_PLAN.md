# Dataset Plan: 3×3 Matrix-Multiplication Tensor-Rank Search

**Purpose:** define exactly what data to build, how to store it, how to validate it, and how to use it to train a model whose long-term target is an exact rank-22 decomposition of the \(3\times3\) matrix-multiplication tensor.

**Status:** planning document. No dataset pipeline has been implemented yet.

---

## 1. Mission

Build a dataset system that teaches a model to understand and search the manifold of exact bilinear matrix-multiplication algorithms.

The main objective is not generic matrix-product prediction. The objective is:

> Given the \(3\times3\) matrix-multiplication tensor and a rank budget \(r\), produce or repair coefficients \(U,V,W\) whose Brent-equation residual is exactly zero in exact arithmetic.

The final target is rank \(r=22\), but the training data must start from known rank-23 schemes, smaller matrix-multiplication tensors, synthetic tensor factorizations, and procedurally generated correction tasks.

---

## 2. Non-negotiable design rules

1. **Exactness beats numerical fit.** Floating-point residual is a training signal, never proof. Final success requires exact rational arithmetic.
2. **Never label near-misses as solutions.** Low residual, border-rank behavior, or failed SAT searches are not evidence of impossibility or success.
3. **Respect coefficient domains.** Integer, ternary, rational, real, complex, and finite-field schemes are different mathematical objects.
4. **Do not hard-restrict the main search to integer/ternary coefficients.** The late-2026 \(\mathbb F_2\) results appear to rule out integer rank-22 schemes. Rational coefficients with even denominators are especially interesting.
5. **Split by scheme/invariant groups, not random rows.** Randomly splitting terms or near-duplicate schemes causes severe leakage.
6. **Every generated artifact needs provenance.** Source scheme, transformation, seed, generator version, coefficient domain, and index convention must be recorded.
7. **Raw downloaded datasets stay out of git.** They belong under `data/raw/` or external storage and are covered by `.gitignore`.
8. **The verifier is part of the dataset.** A data row is not valid unless the exact verifier accepts its claimed positive labels.

---

## 3. Canonical mathematical representation

### 3.1 Tensor target

Use the trace-form encoding of the matrix-multiplication tensor:

\[
M_3=\sum_{i,j,k=1}^{3}E_{ij}\otimes E_{jk}\otimes E_{ki}.
\]

After flattening each \(3\times3\) matrix into nine coordinates, this is a \(9\times9\times9\) tensor with exactly 27 nonzero entries.

A rank-\(r\) decomposition is represented by three matrices:

\[
U,V,W\in\mathbb F^{r\times9},
\]

where row \(\ell\) of each matrix defines one rank-one term

\[
u_\ell\otimes v_\ell\otimes w_\ell.
\]

The exact residual is

\[
\mathcal E(U,V,W)
=
M_3-\sum_{\ell=1}^{r}u_\ell\otimes v_\ell\otimes w_\ell.
\]

A positive solution requires all 729 tensor entries, equivalently all 729 Brent equations, to match exactly.

### 3.2 Index convention

The rank-23 dataset uses a trace/transposed-output convention. Do not silently mix it with a naive row-major output convention.

Every dataset row must contain:

```json
{
  "tensor_convention": "matmul333_trace_transposed_output_v1",
  "flattening": "row_major_3x3_to_9"
}
```

If a conversion layer is introduced, it must be tested by verifying many known rank-23 schemes before any generated data is trusted.

### 3.3 Exact coefficient representation

Canonical storage must preserve exact values. Do not store only floats.

Recommended exact representation:

- rational coefficients as strings of the form `"p/q"`;
- integers as strings or integers with denominator 1;
- floating-point copies may be added as training conveniences, but must be marked non-canonical.

For binary performance-oriented shards, either:

- store numerator and denominator arrays using sufficiently wide integers after validating range; or
- store a coefficient table of exact rational strings plus integer indices into that table.

---

## 4. Canonical storage layout

Use two layers:

1. **Metadata rows:** JSONL, easy to inspect and diff.
2. **Tensor payloads:** compressed binary shards, efficient for training.

Suggested layout:

```text
data/
  raw/                         # downloaded upstream artifacts, not committed
    rank23_3x3_dataset/
    alphatensor/
    frostt/
    catalogs/
  canonical/                   # validated exact schemes and tensors
    schemes_rank23_manifest.jsonl
    schemes_rank23_shards/
    tensors/
  generated/                   # procedurally generated training examples
    repair/
    denoise/
    missing_term/
    residual_correction/
    synthetic_cp/
    matrix_triples/
    cross_format/
    negative_near_miss/
  rl/
    tensor_game_tasks.jsonl
  splits/
    rank23_train.jsonl
    rank23_val.jsonl
    rank23_test.jsonl
    leakage_report.json
  manifests/
    dataset_manifest.json
    checksums.sha256
    schema_version.json
```

Large payload files should not be committed. Small manifests, schemas, and validation reports can be committed if useful.

---

## 5. Core row schemas

### 5.1 Exact scheme row

One row per exact decomposition.

```json
{
  "schema_version": "scheme.v1",
  "scheme_id": "rank23_000000",
  "source": "dronperminov/rank23_3x3_dataset",
  "source_filename": "example.json",
  "dimension": [3, 3, 3],
  "rank": 23,
  "coefficient_domain": "Q",
  "coefficient_class": "ZT|Z|Q",
  "tensor_convention": "matmul333_trace_transposed_output_v1",
  "payload_uri": "canonical/schemes_rank23_shards/shard_000.npz#row/0",
  "rank_pattern": "...",
  "invariants": {
    "f_xyz": "...",
    "g_w": "...",
    "nnz": 0
  },
  "verification": {
    "exact_residual_zero": true,
    "verifier_version": "verify.v1",
    "verified_at": "ISO-8601 timestamp"
  },
  "provenance": {
    "downloaded_at": "ISO-8601 timestamp",
    "upstream_commit": "git hash if available",
    "license": "upstream license or unknown"
  }
}
```

### 5.2 Supervised transformation row

One row per denoising, repair, completion, or correction task.

```json
{
  "schema_version": "transform_task.v1",
  "example_id": "missing_term_000000000",
  "task_type": "missing_term_repair|denoise|coefficient_completion|residual_correction",
  "base_scheme_id": "rank23_000000",
  "dimension": [3, 3, 3],
  "rank_budget": 23,
  "coefficient_domain": "Q",
  "tensor_convention": "matmul333_trace_transposed_output_v1",
  "input_payload_uri": "generated/missing_term/shard_000.npz#row/0",
  "gold_payload_uri": "generated/missing_term/shard_000.npz#gold/0",
  "corruption": {
    "type": "delete_term|add_noise|zero_coefficients|replace_term|permute_terms|gauge_rescale",
    "parameters": {},
    "seed": 0
  },
  "gold": {
    "available_for_supervised_training": true,
    "hide_from_model_input": true
  },
  "verification": {
    "type": "exact_brent_residual",
    "gold_exact_residual_zero": true
  },
  "provenance": {
    "generator": "build_missing_term.py",
    "generator_version": "0.1.0",
    "seed": 0
  }
}
```

### 5.3 Matrix-triple row

Matrix triples are diagnostics and augmentation, not the primary exact objective.

```json
{
  "schema_version": "matrix_triple.v1",
  "example_id": "triple_000000000",
  "distribution": "uniform_minus1_plus1|gaussian|small_integer|rational_small_denominator|sparse|low_rank|symmetric",
  "a_uri": "generated/matrix_triples/shard_000.npz#a/0",
  "b_uri": "generated/matrix_triples/shard_000.npz#b/0",
  "ab_uri": "generated/matrix_triples/shard_000.npz#ab/0",
  "coefficient_domain": "Q|R|F_p",
  "seed": 0
}
```

Most matrix triples should be generated on the fly. Store fixed validation/test triples so evaluation is reproducible.

### 5.4 Synthetic CP-factorization row

Used to teach the general factorization operator on random tensors with known rank.

```json
{
  "schema_version": "synthetic_cp.v1",
  "example_id": "cp_000000000",
  "shape": [9, 9, 9],
  "true_rank": 5,
  "rank_budget": 5,
  "coefficient_domain": "Q",
  "factor_payload_uri": "generated/synthetic_cp/shard_000.npz#factors/0",
  "tensor_payload_uri": "generated/synthetic_cp/shard_000.npz#tensor/0",
  "sparsity": "dense|sparse|ternary|small_rational",
  "seed": 0
}
```

Vary shapes and ranks. Do not use only \(9\times9\times9\), or the model may overfit one tensor shape rather than learning factorization.

### 5.5 TensorGame RL row

For reinforcement learning, store initial conditions and exact verifier configuration, not gold solution coefficients unless a known solution exists.

```json
{
  "schema_version": "tensor_game_task.v1",
  "task_id": "tensor_game_r22_seed000000",
  "dimension": [3, 3, 3],
  "target_tensor_uri": "canonical/tensors/matmul_3-3-3_trace_v1.npz",
  "rank_budget": 22,
  "step_budget": 22,
  "coefficient_domain": "Q",
  "initial_state": "target_tensor|perturbed_rank23|random_initialization",
  "reward": {
    "success": "exact_zero_residual_within_budget",
    "success_value": 1.0,
    "failure_value": 0.0,
    "shaping_enabled_by_default": false
  },
  "metrics": [
    "final_frobenius_residual",
    "max_abs_residual",
    "violated_equation_count",
    "coefficient_growth",
    "gauge_conditioning"
  ],
  "seed": 0
}
```

The exact reward should be binary: 1 if exact zero is reached within the budget, 0 otherwise. Residual reduction can be logged as a metric. If reward shaping is later enabled, it must be machine-verifiable and must not dominate exact correctness.

---

## 6. Dataset families to build

### D1. Canonical rank-23 exact schemes

**Source:** `dronperminov/rank23_3x3_dataset`.

**Contents:** all 62,029 schemes that pass validation.

**Purpose:**

- supervised positive examples;
- analysis of coefficient distributions, sparsity, rank patterns, and invariants;
- base objects for corruption/repair tasks.

**Required processing:**

1. clone upstream dataset into `data/raw/rank23_3x3_dataset/`;
2. load every scheme using the upstream loader/convention;
3. verify exact residual zero;
4. record coefficient class, nonzero count, rank pattern, and invariants;
5. deduplicate exact byte-identical duplicates;
6. group schemes by rank pattern and stronger available invariants;
7. write canonical shards and manifest.

**Acceptance criterion:** every canonical positive scheme verifies exactly zero.

### D2. Exact target tensor dataset

**Sources:** generated locally and cross-checked against FROSTT.

**Contents:**

- canonical \(9\times9\times9\) target tensor;
- sparse coordinate list;
- dense tensor cache;
- hash/checksum;
- conversion tests.

**Purpose:** universal residual target for all tasks.

**Acceptance criterion:** locally generated tensor and FROSTT tensor agree after documented conversion; the tensor has exactly 27 nonzero entries in the correct positions.

### D3. Random matrix triples

**Generation:** unlimited on-the-fly train data, fixed validation/test shards.

**Distributions:**

- uniform entries in \([-1,1]\);
- Gaussian entries;
- small integers;
- small-denominator rationals;
- sparse matrices;
- low-rank matrices;
- symmetric/structured matrices.

**Purpose:** diagnostics, auxiliary loss, comparison with MatMulNet-style training.

**Important limitation:** correct behavior on random triples is weaker than satisfying the tensor equations. Never use triples as the sole objective.

### D4. Perturbation-and-recovery tasks

**Generation:** start from exact rank-23 schemes, apply controlled corruption, train the model to restore exactness.

Corruption types:

1. add continuous noise to a subset of coefficients;
2. quantize or round coefficients;
3. zero coefficients;
4. replace one rank-one term with a random term;
5. permute terms;
6. apply gauge-rescaling within terms;
7. delete one or more terms;
8. perturb only \(U\), only \(V\), only \(W\), or all three.

**Gold output:** the original exact scheme or a correction vector that restores it.

**Initial v0.1 size target:** approximately 50k examples generated from 10k distinct base schemes, five variants per scheme.

**Acceptance criterion:** every gold output verifies exactly zero; every corrupted input has nonzero exact or numerical residual except for transformations that are exact symmetry operations.

### D5. Missing-term completion tasks

**Generation:** delete one term from a rank-23 scheme. The model sees 22 valid terms plus the target/residual and must propose a replacement term.

This is the most important bridge between rank 23 and rank 22 because it trains term-level completion without pretending that a full rank-22 decomposition is known.

Variants:

- delete one random term;
- delete the densest term;
- delete the sparsest term;
- delete a term selected by rank pattern;
- provide either the residual tensor or the partial scheme plus target tensor.

**Initial v0.1 size target:** approximately 30k examples generated from 10k distinct base schemes, three deletions per scheme.

**Acceptance criterion:** replacing the missing term with gold produces exact zero residual.

### D6. Residual-correction trajectories

**Generation:** create multi-step repair examples rather than single-shot completion.

Example trajectory:

1. start with exact rank-23 scheme;
2. perturb it;
3. compute residual;
4. model proposes a correction;
5. correction is applied;
6. residual is recomputed;
7. repeat for a bounded number of steps.

Store either full trajectories or transition tuples:

\[
(S_t,a_t,S_{t+1},r_t)
\]

where \(S_t\) is the current coefficient/residual state and \(a_t\) is a correction.

**Purpose:** train iterative refinement rather than one-shot prediction.

**Acceptance criterion:** trajectory metadata must distinguish expert corrections, model-generated corrections, random corrections, and optimizer-generated corrections.

### D7. Synthetic CP-factorization dataset

**Generation:** sample random factors, construct the tensor exactly, then train the model to recover factors.

Curriculum axes:

- tensor shape;
- true rank;
- overcomplete versus exact rank budget;
- coefficient domain;
- coefficient magnitude;
- sparsity;
- noise level;
- degeneracy/gauge conditioning.

**Purpose:** teach CP decomposition as a general operator before specializing to matrix multiplication.

**Acceptance criterion:** the constructed tensor exactly equals the sum of its stored factors.

### D8. Cross-format matrix-multiplication dataset

**Sources:** AlphaTensor, Matrix Multiplication Catalog, Sedoglavic FMM catalog, smaller generated cases.

**Contents:** schemes for smaller square and rectangular matrix-multiplication tensors, especially cases with known rank.

Priority order:

1. \(\langle2,2,2\rangle\) / Strassen rank 7;
2. small rectangular cases;
3. formats with many independently discovered schemes;
4. finite-field schemes from AlphaTensor;
5. larger cases only after the pipeline is stable.

**Purpose:** transfer learning and prevention of overfitting to the \(3\times3\) case.

**Acceptance criterion:** every scheme is tagged with dimension, coefficient domain, tensor convention, source, and exact verification status.

### D9. Negative and near-miss examples

**Generation:**

- random coefficient triples;
- corrupted exact schemes;
- rank-23 schemes truncated to 22 terms;
- approximate numerical decompositions;
- failed continuous-search candidates;
- SAT subproblems with unknown or unsatisfiable status.

**Labels must be precise:**

- `invalid_exact_scheme` for corrupted/random examples;
- `unknown` for unresolved search candidates;
- `approximate_only` for numerical near-misses;
- never `proof_of_impossibility` unless there is a real mathematical proof.

**Purpose:** teach failure geometry and prevent the model from treating every low-residual object as valid.

### D10. TensorGame RL taskset

**Generation:** episodic rather than fixed supervised rows.

State:

- current residual tensor;
- current partial decomposition;
- step number;
- rank budget;
- coefficient-domain constraints;
- optional normalization/gauge features.

Action:

- propose one rank-one term;
- or propose a correction to multiple terms;
- or choose a discrete structural constraint followed by continuous refinement.

Reward:

- exact zero residual within budget: 1;
- otherwise: 0 by default.

Metrics:

- residual norm;
- violated equation count;
- coefficient growth;
- term rank profile;
- conditioning;
- novelty/invariants if a valid scheme is found.

**Important:** this is an environment/taskset, not a static dataset. Fixed evaluation tasks should still be stored so model comparisons are reproducible.

### D11. Search-artifact dataset

Once search starts, save every serious candidate as scientific data:

- initial coefficients;
- final coefficients;
- optimizer/architecture configuration;
- residual curve;
- coefficient growth;
- exactification attempts;
- whether exact verification passed;
- hardware/runtime metadata.

This dataset is essential even if no rank-22 solution is found, because it characterizes failure modes and possible border-rank behavior.

---

## 7. Splitting and leakage control

### 7.1 Rank-23 supervised split

Do not split individual terms randomly. Split whole schemes.

Preferred grouping hierarchy:

1. exact scheme identity;
2. canonical coefficient hash;
3. rank pattern;
4. stronger equivalence invariants where available;
5. coefficient class and sparsity bucket.

Initial target split:

- train: 80%;
- validation: 10%;
- test: 10%.

The split must be group-aware. If two schemes share a rank pattern or strong invariant, they should normally remain in the same split unless the evaluation is explicitly designed to measure same-pattern interpolation.

Maintain two validation tracks:

- **interpolation:** same broad distribution as train;
- **generalization:** held-out rank patterns/invariants/coefficient classes.

### 7.2 Generated-task leakage

A corruption task inherits the split of its base scheme. Never generate train and validation examples from the same base scheme unless deliberately measuring memorization.

### 7.3 Cross-format leakage

Cross-format transfer evaluation should hold out entire matrix dimensions. For example, train on several small rectangular formats and test on a format never seen during training.

---

## 8. Curriculum and mixture plan

### Phase 0: infrastructure validation

No model training yet.

Deliverables:

- exact tensor builder;
- exact rational verifier;
- dataset loaders;
- canonical rank-23 shards;
- validation report.

Exit criteria:

- all canonical positives verify exactly;
- corrupted examples fail verification;
- conversion conventions are tested;
- fixed train/val/test manifests exist.

### Phase 1: factorization literacy

Data mixture suggestion:

- 40% synthetic CP tasks;
- 30% small matrix-multiplication formats;
- 20% matrix triples;
- 10% rank-23 supervised reconstruction.

Goal: learn the factorization operator and basic bilinear structure.

### Phase 2: rank-23 manifold literacy

Data mixture suggestion:

- 35% rank-23 denoising;
- 25% missing-term completion;
- 20% coefficient completion;
- 10% cross-format schemes;
- 10% matrix triples.

Goal: learn the geometry and symmetries of exact schemes.

### Phase 3: residual correction

Data mixture suggestion:

- 50% residual-correction transitions;
- 20% missing-term completion;
- 15% perturbation recovery;
- 10% synthetic CP hard cases;
- 5% random matrix triples.

Goal: iterative repair and search behavior.

### Phase 4: rank-22 search

Use RL/population search rather than ordinary supervised training.

Initial task distribution:

- 50% random rank-22 initializations;
- 30% truncated rank-23 schemes;
- 20% perturbed near-complete schemes.

Exact reward remains binary. Log residual metrics continuously.

### Phase 5: exactification dataset

For the best numerical candidates, generate a specialized dataset of:

- gauge-normalized candidates;
- coefficient histograms;
- denominator candidates;
- algebraic-number guesses;
- exact verification outcomes.

This phase is search-driven and cannot be fully specified before numerical evidence exists.

---

## 9. Validation harness

Every dataset build must produce a machine-readable validation report.

### 9.1 Structural checks

- correct tensor shapes;
- correct flattening order;
- no NaN or infinite values;
- denominator never zero;
- rank matches matrix row count;
- payload URIs resolve;
- schema version present;
- provenance present.

### 9.2 Mathematical checks

For every positive exact scheme:

\[
\mathcal E(U,V,W)=0
\]

using exact rational arithmetic.

For corrupted examples:

- measure exact residual where practical;
- measure numerical Frobenius and max-abs residual;
- do not require every corruption to be invalid if the corruption is a symmetry operation.

### 9.3 Leakage checks

- no duplicated payload hash across splits;
- no base scheme shared across train/validation/test for generated repair tasks;
- rank-pattern distribution reported per split;
- coefficient-class distribution reported per split.

### 9.4 Gold acceptance tests

Every task family must pass two tests:

1. **Gold test:** gold output receives maximum supervised score or exact reward.
2. **Null test:** untouched/random output receives failure score.

This mirrors the environment-validation principle: a verifier that accepts everything is useless, and a verifier that rejects gold is broken.

---

## 10. Evaluation benchmarks to freeze early

Create fixed benchmark suites before heavy training.

### B1. Rank-23 repair benchmark

- held-out exact schemes;
- one or more terms deleted/corrupted;
- measure exact repair rate and residual reduction.

### B2. Cross-format generalization benchmark

- train on some matrix dimensions;
- test on held-out dimensions;
- measure transfer.

### B3. Synthetic CP benchmark

- known-rank random tensors;
- measure exact factor recovery up to permutation and gauge transformations.

### B4. Rank-22 continuous-search benchmark

- fixed seeds and initializations;
- fixed step/compute budget;
- compare architectures and optimizers on residual distributions.

### B5. Exactification benchmark

- fixed numerical candidates;
- measure whether rational reconstruction and exact verification succeed.

These benchmarks should be versioned and should not be updated merely because a model performs badly on them.

---

## 11. Implementation milestones

### Milestone 1: canonical core

Build:

- `code/tensor_core.py` — target tensor construction and indexing;
- `code/exact_verify.py` — rational residual verifier;
- `code/scheme_io.py` — upstream dataset loading and canonical writing;
- `code/build_canonical_rank23.py`.

Output:

- `data/canonical/schemes_rank23_manifest.jsonl`;
- validation report.

### Milestone 2: split and inspect

Build:

- group-aware splitting;
- coefficient/sparsity/invariant statistics;
- leakage report;
- visualization notebooks or scripts.

Output:

- fixed train/validation/test manifests;
- dataset card summarizing distributions.

### Milestone 3: first generated supervised datasets

Build generators for:

- denoising;
- missing-term completion;
- coefficient completion;
- perturbation recovery.

Output:

- v0.1 generated shards;
- validation reports;
- gold/null tests.

### Milestone 4: procedural synthetic data

Build:

- random matrix-triple generator;
- synthetic CP generator;
- cross-format normalizer.

Output:

- fixed validation suites;
- on-the-fly training generators.

### Milestone 5: residual-correction transitions

Build:

- trajectory recorder;
- correction-transition schema;
- optimizer-generated correction logging.

Output:

- residual-correction dataset v0.1.

### Milestone 6: TensorGame taskset

Build:

- episodic task definitions;
- exact reward function;
- fixed evaluation seeds;
- metric logging.

Output:

- `data/rl/tensor_game_tasks.jsonl`;
- verifier validation report.

### Milestone 7: search-artifact logging

Build:

- experiment artifact schema;
- residual curve logging;
- exactification attempt logging;
- candidate comparison reports.

Output:

- reproducible search database under `artifacts/`, not git.

---

## 12. Suggested v0.1 build sizes

These are practical starting sizes, not sacred numbers.

| Dataset | Initial size target | Storage mode |
|---|---:|---|
| Canonical rank-23 schemes | all valid upstream schemes | binary shards + JSONL manifest |
| Missing-term completion | ~30k | generated shards |
| Perturbation recovery | ~50k | generated shards |
| Residual correction | ~25k transitions | generated shards |
| Fixed matrix-triple validation | 10k | generated shards |
| Fixed synthetic CP validation | 10k | generated shards |
| Cross-format exact schemes | all practical small cases | canonical shards |
| TensorGame evaluation tasks | 1k fixed seeds | JSONL |
| Training matrix triples / synthetic CP | generated on the fly | no fixed storage required |

Start smaller if iteration speed matters. A validated 10k-example dataset is more useful than a broken million-example dataset.

---

## 13. Licensing and redistribution

Before redistributing upstream data outside this local workspace:

1. record upstream licenses in the manifest;
2. prefer linking/cloning instructions over copying large datasets into git;
3. if exporting derived datasets publicly, verify that the upstream licenses permit redistribution;
4. cite the original papers and repositories.

The GitHub repo should contain code, schemas, small validation fixtures, and documentation — not multi-hundred-megabyte raw datasets.

---

## 14. Main failure modes to avoid

1. **Convention mismatch.** A correct scheme looks wrong because \(W\) or matrix entries were flattened differently.
2. **Float exactness hallucination.** Treating \(10^{-12}\) residual as zero.
3. **Rank-23 overfitting.** Learning to reproduce known schemes without improving search.
4. **Symmetry leakage.** Counting equivalent schemes as independent generalization successes.
5. **Border-rank confusion.** Interpreting degenerate numerical convergence as exact low-rank structure.
6. **Reward hacking.** Letting shaped rewards dominate exact correctness or reward coefficient shrinkage without tensor correctness.
7. **Unlabeled provenance.** Being unable to reproduce whether a candidate came from the model, optimizer, upstream data, or manual intervention.
8. **Dataset bloat.** Saving unlimited procedural data instead of saving seeds and generator versions.

---

## 15. Immediate next build order

The first implementation sprint should be small and exact:

1. implement target tensor construction;
2. implement exact rational verification;
3. clone and inspect the rank-23 dataset;
4. load and verify 10 schemes;
5. load and verify 1,000 schemes;
6. write canonical schema and manifest;
7. implement group-aware splitting;
8. build missing-term completion v0.1;
9. run gold/null validation;
10. only then start model training.

The first dataset milestone is complete when a known gold repair scores exactly correct, a random repair scores incorrect, and the split report shows no base-scheme leakage.

---

## 16. Success definition for the dataset system

The dataset system is successful if it lets us answer these questions cleanly:

- Can the architecture repair known exact schemes better than random search, gradient descent, ALS, and MatMulNet-style baselines?
- Does it generalize across rank patterns, coefficient classes, and matrix dimensions?
- Can it reduce the exact tensor residual under a strict rank budget?
- Does it produce candidates that survive exact rational verification?
- If it fails, do the logged artifacts explain whether failure came from optimization, conditioning, coefficient structure, or the wrong inductive bias?

That is the point of the data: not merely to be large, but to make progress measurable and failures scientifically useful.
