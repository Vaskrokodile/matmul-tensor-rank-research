# Research Briefing: The Tensor Rank of 3×3 Matrix Multiplication

**Last checked:** 2026-11-26  
**Primary target:** find or rule out an exact rank-22 bilinear algorithm for multiplying two 3×3 matrices over \(\mathbb Q\), \(\mathbb R\), or \(\mathbb C\).

> **Frontier-status warning.** Several important 2026 results are very recent preprints and/or machine-checked Lean developments rather than long-settled peer-reviewed literature. Lean checking is strong evidence for the formal statement, but it does not by itself establish novelty, community acceptance, or correctness of informal prose around the proof. Treat the status below as the current frontier, not as immutable truth.

**Dataset execution plan:** see [`DATASET_PLAN.md`](DATASET_PLAN.md) for the concrete data schemas, generation pipeline, splitting rules, validation harness, curriculum, and implementation milestones.

---

## 1. Why this problem is cool

Matrix multiplication is one of the most important computational primitives in science, machine learning, graphics, optimization, cryptography, and numerical simulation.

For \(2\times2\) matrices, Strassen's algorithm uses 7 multiplications instead of the naive 8, and 7 is optimal. For \(3\times3\) matrices, Laderman found a 23-multiplication algorithm in 1976. Nobody knows whether 22 or fewer multiplications are possible over the ordinary number systems.

This is the smallest square matrix-multiplication format whose exact tensor rank is still unknown over characteristic-zero fields. It is concrete, finite-dimensional, easy to verify, and directly connected to real computation.

---

## 2. The mathematical object

### 2.1 Matrix multiplication as a tensor

Matrix multiplication is bilinear: it is linear in the first input matrix and linear in the second input matrix. Therefore it can be represented exactly by an order-3 tensor.

A convenient symmetric encoding is the trace form:

\[
M_3=\sum_{i,j,k=1}^{3} E_{ij}\otimes E_{jk}\otimes E_{ki},
\]

where \(E_{ij}\) are matrix units. After vectorizing each \(3\times3\) factor into 9 coordinates, \(M_3\) is a tensor of shape

\[
9\times9\times9.
\]

It is extremely sparse: only 27 entries are nonzero, corresponding to the 27 scalar multiplications in the naive algorithm.

Different catalogs use slightly different flattening and transposition conventions. This matters when parsing data. The currently most important dataset uses the trace/transposed-output convention described below.

### 2.2 Rank-one decompositions

A rank-\(r\) decomposition is an expression

\[
M_3=\sum_{\ell=1}^{r} u^{(\ell)}\otimes v^{(\ell)}\otimes w^{(\ell)}.
\]

Every such decomposition is exactly a bilinear matrix-multiplication algorithm using \(r\) essential multiplications:

\[
p_\ell =
\left(\sum_{i,j} u^{(\ell)}_{ij}a_{ij}\right)
\left(\sum_{i,j} v^{(\ell)}_{ij}b_{ij}\right),
\qquad \ell=1,\ldots,r,
\]

followed by fixed linear combinations of the products \(p_\ell\) to form the nine output entries.

The smallest possible \(r\) is the **tensor rank** of \(M_3\), also called the **bilinear complexity** of \(3\times3\) matrix multiplication.

### 2.3 The Brent equations

Let \(U,V,W\in\mathbb F^{r\times9}\), with rows \(u^{(\ell)},v^{(\ell)},w^{(\ell)}\). They define a valid rank-\(r\) scheme if and only if

\[
\sum_{\ell=1}^{r}
u^{(\ell)}_{i_1,i_2}
v^{(\ell)}_{j_1,j_2}
w^{(\ell)}_{k_1,k_2}
=
\delta_{i_2j_1}\delta_{j_2k_1}\delta_{k_2i_1}
\]

for every

\[
1\le i_1,i_2,j_1,j_2,k_1,k_2\le3,
\]

where \(\delta_{ab}\) is the Kronecker delta.

This gives:

- \(3^6=729\) cubic polynomial equations;
- \(27r\) coefficient variables;
- for \(r=22\), exactly \(594\) variables;
- for \(r=23\), exactly \(621\) variables.

A proposed solution is valid only if all 729 equations hold exactly in the claimed coefficient field.

---

## 3. The exact open problem

### Boss-level constructive target

Find coefficients \(U,V,W\) with \(r\le22\), over \(\mathbb Q\), \(\mathbb R\), or \(\mathbb C\), satisfying all 729 Brent equations exactly.

A rank-22 construction would already be a major result. A rank-21 construction would be even more dramatic.

### Boss-level negative target

Prove that no rank-22 decomposition exists over a chosen characteristic-zero field. Any shorter decomposition can be represented as a length-22 decomposition by splitting one term into two half-weight copies, so ruling out length 22 rules out all ranks at most 22 and establishes rank 23 exactly, assuming the standard bilinear model.

### Important coefficient-field distinction

The answer depends on what coefficients are allowed:

- integer or ternary coefficients;
- rational coefficients;
- real coefficients;
- complex coefficients;
- finite-field coefficients.

These are different problems. A construction or lower bound in one setting does not automatically transfer to another.

---

## 4. Current status and recent results

### 4.1 Classical established results

| Result | Meaning | Source |
|---|---|---|
| Laderman 1976 | \(R(M_3)\le23\) | Explicit noncommutative 23-multiplication algorithm |
| Bläser 2003 | \(R(M_3)\ge19\) over arbitrary fields | Peer-reviewed substitution-method lower bound |

Links:

- Laderman paper: <https://doi.org/10.1090/S0002-9904-1976-13988-2>
- Bläser paper: <https://dl.acm.org/doi/10.1016/S0885-064X%2802%2900007-9>
- Bläser survey, *Fast Matrix Multiplication*: <https://theoryofcomputing.org/articles/gs005/gs005.pdf>

### 4.2 Major 2026 developments

#### Claimed/formalized lower bound 21 over every field

Andrey Ivanov released a Lean 4 development claiming

\[
R_K\langle3,3,3\rangle\ge21
\]

for every field \(K\).

Links:

- Repository: <https://github.com/AIV5/mmrank21>
- Zenodo archive: <https://doi.org/10.5281/zenodo.23324838>

**Caveat:** the repository itself says the expository notes are AI-generated and that the result had not undergone independent mathematical or peer review. The Lean proof is mechanically checkable, but independent expert review is still important.

If this result holds up, then over \(\mathbb Q,\mathbb R,\mathbb C\), the exact rank can only be 21, 22, or 23.

#### Claimed exact rank 23 over \(\mathbb F_2\)

Tejasvi Singh Tomar's October 2026 preprint claims

\[
R_{\mathbb F_2}\langle3,3,3\rangle=23.
\]

The proof is computational and includes Lean-checked certificates.

Links:

- Paper: <https://arxiv.org/abs/2610.11823>
- Kernel-only Lean proof: <https://github.com/tejasvi/rank333-f2-kernel>
- Lean proof with programs/data: <https://github.com/tejasvi/rank333-f2>
- Archived data: <https://doi.org/10.5281/zenodo.23484413>

Any integer-coefficient rank-22 scheme could be reduced modulo 2 to produce an \(\mathbb F_2\) rank-22 scheme. Therefore, if the \(\mathbb F_2\) result is correct, integer-coefficient rank 23 is optimal. Laderman's \(0,\pm1\) construction still supplies the matching upper bound of 23.

**Strategic consequence:** do not waste your main search trying to find a rank-22 ternary or integer scheme. The interesting remaining constructions need rational coefficients with even denominators, real algebraic/irrational coefficients, or complex coefficients.

#### Huge new rank-23 dataset

Andrew Perminov released a dataset of **62,029 pairwise inequivalent rank-23 schemes** on 2026-11-23.

Links:

- Paper: <https://arxiv.org/abs/2611.31155>
- Dataset: <https://github.com/dronperminov/rank23_3x3_dataset>

Coefficient classes in the dataset:

- 21,585 ternary schemes, coefficients in \(\{-1,0,1\}\);
- 22,130 integer schemes;
- 18,314 rational schemes.

Each scheme is stored in JSON, plain text, and Maple formats, with a verification script.

This is currently the single most important training dataset for this project.

### 4.3 Border rank is a different problem

The **border rank** of a tensor is the smallest \(r\) for which the tensor is a limit of rank-\(r\) tensors. It is not the same as exact rank.

Current literature cited by the 2026 MatMulNet paper gives roughly:

\[
17\le \underline R_{\mathbb C}(M_3)\le20.
\]

In particular, numerical optimization may approximate \(M_3\) well using fewer terms because coefficients blow up along a degeneration. That does **not** prove exact rank \(\le22\).

Relevant links:

- MatMulNet paper: <https://arxiv.org/html/2602.21797>
- Border-rank problem page: <https://clopen.solutions/OP-00067/>

**Critical trap:** a tiny floating-point residual is not a solution. You need exact coefficients satisfying all 729 equations.

### 4.4 Additive complexity side quest

Even at fixed rank 23, researchers continue reducing the number of additions needed to implement the scheme. In 2026, a 55-addition rank-23 scheme was reported.

Links:

- 55-addition paper: <https://arxiv.org/abs/2607.28676>
- Code/certificates: <https://github.com/trylogical/cn122_add55>
- 56-addition predecessor: <https://arxiv.org/html/2604.27645>

This is not the main tensor-rank problem, but improving additions, sparsity, or numerical stability can still be a useful publishable result.

---

## 5. Essential data and code resources

### 5.1 Direct training data

| Resource | What it contains | Why it matters |
|---|---|---|
| `rank23_3x3_dataset` | 62,029 exact rank-23 schemes | Best supervised dataset for learning the solution manifold |
| FROSTT matrix-multiplication tensors | Exact sparse target tensors for multiple dimensions | Clean target tensor data |
| AlphaTensor repository | Exact factorizations found by DeepMind, including finite-field algorithms | Transfer learning and comparison baseline |
| Matrix Multiplication Catalog | Thousands of fast matrix-multiplication schemes across formats | Broad pretraining corpus |
| Sedoglavic FMM catalog | Large catalog of schemes and tensor ranks | Cross-format data and references |

Links:

- Rank-23 dataset: <https://github.com/dronperminov/rank23_3x3_dataset>
- FROSTT tensor page: <http://frostt.io/tensors/matmul/>
- Direct \(3\times3\) tensor download: <https://s3.us-east-2.amazonaws.com/frostt/frostt_data/matrix-multiplication/matmul_3-3-3.tns.gz>
- AlphaTensor: <https://github.com/google-deepmind/alphatensor>
- AlphaTensor Nature paper: <https://www.nature.com/articles/s41586-022-05172-4>
- Matrix Multiplication Catalog: <https://github.com/solven-eu/matmulcatalog>
- Live catalog: <https://www.solven.eu/matmulcatalog/>
- Sedoglavic catalog: <https://fmm.univ-lille.fr/>
- Laderman catalog entry: <https://fmm.univ-lille.fr/3x3x3.html>

### 5.2 Neural-search baselines

| Resource | What it does |
|---|---|
| MatMulNet | Trains a differentiable bilinear architecture on random triples \((A,B,AB)\) and studies exact rank/border-rank behavior |
| `numerical-fast-matmul` | Gradient descent plus alternating least squares for exact scheme discovery |
| `ternary_flip_graph` | Flip-graph search over coefficient schemes |
| `FastMatrixMultiplication` | General scheme loading, verification, invariants, and catalog utilities |

Links:

- MatMulNet: <https://github.com/MarzialiS/MatMulNet>
- MatMulNet paper: <https://arxiv.org/html/2602.21797>
- GradALS implementation: <https://github.com/dronperminov/numerical-fast-matmul>
- Flip graph tool: <https://github.com/dronperminov/ternary_flip_graph>
- Main research utilities: <https://github.com/dronperminov/FastMatrixMultiplication>

### 5.3 SAT/constraint-solving data

The Brent equations over finite fields can be encoded as hard SAT/constraint problems.

Links:

- Heule matrix challenges: <https://github.com/lukehutch/SAT-benchmarks/tree/main/heule-matrix-challenges>
- SAT local-search paper: <https://arxiv.org/abs/1903.11391>
- Heule–Kauers–Seidl paper: <https://arxiv.org/abs/1905.10192>

These are useful if your architecture is intended to reason over discrete constraints rather than only continuous coefficients.

### 5.4 AlphaEvolve comparison

AlphaEvolve matched rank 23 for \(3\times3\) but did not beat it. It did improve several other matrix-multiplication formats, including \(4\times4\) complex multiplication.

Links:

- AlphaEvolve paper: <https://arxiv.org/abs/2506.13131>
- AlphaEvolve results: <https://github.com/google-deepmind/alphaevolve_results>
- DeepMind overview: <https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/>

Use this as a strong baseline and as evidence that generic evolutionary search alone has not cracked the rank-22 barrier.

---

## 6. What data should you train on?

There is no single canonical dataset labeled “rank-22 solutions,” because nobody knows whether they exist. The right approach is a curriculum combining exact supervised data, procedurally generated data, and search/RL data.

### 6.1 Supervised exact schemes

Use the 62,029 rank-23 schemes as positive examples.

Each example is a triple:

\[
(U,V,W)\in\mathbb F^{23\times9}\times\mathbb F^{23\times9}\times\mathbb F^{23\times9}.
\]

Useful prediction targets include:

- the full coefficient matrices;
- individual rank-one terms;
- rank patterns and other invariants;
- coefficient class: ternary, integer, rational;
- sparsity patterns;
- correction vectors that map a perturbed scheme back to an exact scheme.

**Important:** many schemes may be related by symmetries or transformations even when their rank patterns differ. Split train/test data by rank pattern or invariant, not randomly row-by-row, if you want a meaningful generalization measurement.

### 6.2 The exact target tensor

You can generate the \(9\times9\times9\) tensor yourself. It has exactly 27 ones. Alternatively download it from FROSTT.

This should be the primary input/residual target for exact decomposition training. Random matrix triples are useful, but the tensor equations are the actual mathematical object.

### 6.3 Random matrix triples

Generate unlimited samples

\[
(A,B,AB)
\]

with entries sampled from distributions such as:

- uniform in \([-1,1]\);
- Gaussian;
- integers in a small range;
- rational numbers with small denominators;
- structured/sparse matrices;
- matrices with symmetries or low rank.

MatMulNet used 10,000 training triples and 1,000 validation triples with entries uniform in \([-1,1]\). This tests whether a learned bilinear circuit computes correct products, but it is weaker than directly enforcing the tensor equations. Use triples as augmentation or diagnostics, not as the only objective.

### 6.4 Cross-format transfer data

Train on smaller and rectangular matrix-multiplication tensors:

- \(\langle2,2,2\rangle\), whose rank 7 is known;
- \(\langle2,2,3\rangle\), \(\langle2,3,3\rangle\), and other small rectangular cases;
- \(4\times4\) and larger cases where many exact decompositions exist;
- finite-field versions from AlphaTensor;
- schemes in the MMC/FMM catalogs.

The goal is to teach the architecture general bilinear-factorization structure rather than memorizing one tensor.

### 6.5 Perturbation-and-recovery data

Take exact rank-23 schemes and generate tasks such as:

1. add noise to some coefficients;
2. zero out one term;
3. replace one rank-one term with a random term;
4. permute terms;
5. rescale \(u,v,w\) within a term;
6. delete coefficients while preserving others;
7. ask the model to minimize residual or repair the scheme.

This gives unlimited local training data and teaches the model the geometry of the solution manifold.

### 6.6 Synthetic tensor-factorization data

Generate random tensors with known CP rank:

\[
T=\sum_{\ell=1}^{r}u_\ell\otimes v_\ell\otimes w_\ell,
\]

then train the model to recover factors. This does not teach matrix multiplication specifically, but it teaches the factorization operator.

Use multiple coefficient domains:

- real continuous coefficients;
- rational small-denominator coefficients;
- finite fields;
- sparse/ternary coefficients.

### 6.7 Reinforcement-learning data: TensorGame

AlphaTensor formulated decomposition as a single-player game:

1. initialize the state \(S_0\) to the target tensor;
2. at each step choose a rank-one tensor \(u\otimes v\otimes w\);
3. subtract it from the state;
4. win if the residual becomes zero within the step budget.

For this project, the rank-22 game is:

\[
S_{t+1}=S_t-u_t\otimes v_t\otimes w_t,
\qquad S_0=M_3,
\]

with a win condition

\[
S_{22}=0.
\]

A learned model can act as:

- a policy proposing the next rank-one term;
- a value function estimating distance to exact zero;
- a correction operator proposing several terms at once;
- a search heuristic guiding SAT/SMT/continuous refinement.

### 6.8 Negative and near-miss examples

Generate negative data by:

- corrupting exact schemes;
- truncating schemes to 22 terms;
- sampling random coefficient triples;
- constructing approximate numerical decompositions;
- using SAT subproblems known or expected to be unsatisfiable.

These examples should not be labeled as proof that rank 22 is impossible. They are only training signals for residual geometry and failure modes.

---

## 7. The goal your architecture should optimize

The architecture should not merely predict matrix products. Its real objective should be:

> **Produce coefficients \(U,V,W\) that minimize and ultimately exactly zero the Brent-equation residual under a strict term budget.**

For rank \(r\), define the residual tensor

\[
\mathcal E(U,V,W)
=
M_3-\sum_{\ell=1}^{r}u^{(\ell)}\otimes v^{(\ell)}\otimes w^{(\ell)}.
\]

A continuous training loss can be

\[
L_{\text{tensor}}=\|\mathcal E(U,V,W)\|_F^2,
\]

possibly with additional terms:

\[
L =
L_{\text{tensor}}
+\lambda_1 L_{\text{sparsity}}
+\lambda_2 L_{\text{coefficient-size}}
+\lambda_3 L_{\text{quantization}}
+\lambda_4 L_{\text{stability}}.
\]

But final success is binary and exact:

\[
\mathcal E(U,V,W)=0
\]

in exact arithmetic.

### Recommended output modes

1. **Direct factor regression:** predict all of \(U,V,W\) at once.
2. **Term-wise generation:** propose one rank-one term at a time.
3. **Residual correction:** input the current residual and output a correction.
4. **Hybrid proposer/refiner:** neural network proposes structure, then least-squares/SAT/exact arithmetic finishes the solution.
5. **Population-based search:** maintain many diverse candidate decompositions rather than one trajectory.

The hybrid proposer/refiner is probably the most realistic design.

---

## 8. Architecture properties that matter here

Whatever your non-transformer architecture is, this problem exposes specific inductive biases.

### 8.1 Permutation symmetry

The order of the rank-one terms does not matter. If the model treats term order as meaningful, it wastes capacity. You need either:

- permutation-invariant term encoding;
- permutation-equivariant term generation;
- canonical sorting;
- set-valued loss/matching.

### 8.2 Gauge freedom

Within one term,

\[
u\otimes v\otimes w
=
(\alpha u)\otimes(\beta v)\otimes\left(\frac{1}{\alpha\beta}w\right).
\]

This scale freedom can make optimization badly conditioned. Use normalization, gauge fixing, or penalties.

### 8.3 Algebraic symmetry

Matrix multiplication has change-of-basis and cyclic symmetries. Two superficially different schemes may be mathematically equivalent. A strong architecture should either exploit these symmetries or at least avoid counting symmetric copies as independent successes.

### 8.4 Discrete-plus-continuous structure

Exact solutions often have sparse or small rational coefficients, but the search space is fundamentally continuous or algebraic. A useful model needs both:

- continuous geometric refinement;
- discrete/sparse coefficient discovery.

Because integer rank 22 now appears impossible, do not hard-restrict the search to \(\{-1,0,1\}\). Rational coefficients with denominator 2 or other even denominators are particularly interesting because they escape the mod-2 obstruction.

### 8.5 Exactness interface

The model should be connected to an exact verifier using rational arithmetic. Floating-point training is fine for search, but exact arithmetic must decide success.

---

## 9. Suggested training pipeline

### Stage 0: Build exact infrastructure

Before any fancy model work:

1. implement the \(9\times9\times9\) target tensor;
2. implement the Brent-equation residual;
3. implement exact rational verification;
4. load at least one rank-23 scheme and reproduce exact verification;
5. implement random matrix-triple evaluation as a secondary diagnostic.

### Stage 1: Sanity-check on \(2\times2\)

The model should be able to rediscover or represent Strassen's rank-7 decomposition for \(2\times2\) matrices.

If it cannot solve the \(2\times2\) case, it will not solve \(3\times3\).

### Stage 2: Supervised learning on rank-23 schemes

Train on the 62,029 known schemes with tasks such as:

- denoising;
- missing-term reconstruction;
- coefficient prediction;
- invariant prediction;
- scheme completion under constraints.

The point is not just to memorize rank 23. The point is to learn the geometry and symmetries of valid decompositions.

### Stage 3: Residual-correction learning

Start from:

- exact rank-23 schemes;
- perturbed rank-23 schemes;
- random rank-22 initializations;
- rank-23 schemes with one term removed.

Train the model to reduce the exact tensor residual.

### Stage 4: Continuous rank-22 search

Run many independent searches with \(r=22\) over real coefficients. Track:

- final tensor residual;
- coefficient magnitude;
- whether convergence appears finite or degenerate;
- rank patterns of factor matrices;
- whether terms become ill-conditioned;
- whether coefficients approach simple rationals.

A good numerical approximation is not enough, but it can indicate where exactification might work.

### Stage 5: Exact rational reconstruction

If a numerical candidate emerges:

1. normalize/gauge-fix it;
2. look for simple rational or algebraic coefficients;
3. use lattice reduction/integer-relation methods where appropriate;
4. substitute candidate exact values into all 729 equations;
5. independently verify with rational arithmetic.

### Stage 6: Hybrid symbolic search

Use the neural model to propose constraints or partial structure, then use exact methods:

- SAT/SMT solvers;
- Gröbner bases for restricted subproblems;
- alternating least squares;
- Hensel lifting;
- flip graphs;
- integer programming;
- constraint propagation.

The architecture should be a search accelerator, not the sole proof artifact.

---

## 10. Evaluation metrics

Track these separately.

### Primary metrics

- number of violated Brent equations;
- exact zero residual: yes/no;
- rank budget \(r\);
- coefficient field.

### Continuous diagnostics

- Frobenius residual \(\|\mathcal E\|_F\);
- maximum absolute residual \(\|\mathcal E\|_\infty\);
- residual on random matrix triples;
- convergence speed;
- coefficient growth;
- condition number/gauge degeneracy.

### Secondary quality metrics

- number of additions in the resulting straight-line program;
- number of nonzero coefficients;
- numerical stability;
- novelty measured by rank pattern and stronger equivalence invariants;
- transfer performance to other matrix sizes.

### Scientific metrics

- Did you find a genuinely new rank-23 orbit/pattern?
- Did you improve additions or sparsity?
- Did you produce reproducible numerical evidence about rank 22?
- Did you find an exact rank-22 decomposition?
- Did you prove a new lower bound?

---

## 11. Realistic milestone ladder

### Milestone 1: Infrastructure replication

Load and verify known rank-23 schemes exactly. This is mandatory.

### Milestone 2: Learn the rank-23 manifold

Train a model that can repair or generate known rank-23 schemes after perturbation. Compare against MatMulNet, GradALS, flip graphs, and random search.

### Milestone 3: Novel rank-23 schemes

Find schemes with previously unseen rank patterns or useful properties. This is not the main prize, but it is a real contribution if verified.

### Milestone 4: Better practical rank-23 implementation

Reduce additions, improve sparsity, or improve numerical stability. This is more achievable than rank 22 and still useful.

### Milestone 5: Serious rank-22 numerical evidence

Characterize whether rank-22 residuals approach zero finitely or through coefficient divergence/border-rank behavior. This could clarify the geometry even without solving the problem.

### Milestone 6: Exact rank-22 decomposition

This is the breakthrough. If exact coefficients satisfy all 729 Brent equations over \(\mathbb Q\), \(\mathbb R\), or \(\mathbb C\), you have a major result.

### Milestone 7: Proof of impossibility

A proof that rank 22 is impossible over a characteristic-zero field would also be a major result, but this is likely much harder than constructive search.

---

## 12. Concrete download/setup commands

From PowerShell:

```powershell
cd E:\matmul-tensor-rank-research
mkdir data, code, artifacts

# Main supervised dataset: 62,029 rank-23 schemes
git clone --depth 1 https://github.com/dronperminov/rank23_3x3_dataset.git data\rank23_3x3_dataset

# Exact tensor target
Invoke-WebRequest `
  -Uri "https://s3.us-east-2.amazonaws.com/frostt/frostt_data/matrix-multiplication/matmul_3-3-3.tns.gz" `
  -OutFile "data\matmul_3-3-3.tns.gz"

# Neural baseline
git clone --depth 1 https://github.com/MarzialiS/MatMulNet.git code\MatMulNet

# AlphaTensor data and examples
git clone --depth 1 https://github.com/google-deepmind/alphatensor.git data\alphatensor

# General scheme tooling
git clone --depth 1 https://github.com/dronperminov/FastMatrixMultiplication.git code\FastMatrixMultiplication

# GradALS numerical discovery method
git clone --depth 1 https://github.com/dronperminov/numerical-fast-matmul.git code\numerical-fast-matmul

# Flip graph search
git clone --depth 1 https://github.com/dronperminov/ternary_flip_graph.git code\ternary_flip_graph
```

If a repository is large, shallow cloning with `--depth 1` reduces history size but not necessarily the working-tree data size.

To verify the main dataset after cloning:

```powershell
cd E:\matmul-tensor-rank-research\data\rank23_3x3_dataset
python verify.py
```

The full dataset verification may take a while because it checks many schemes in multiple formats. For initial work, verify a small sample first.

---

## 13. Data-format warning

The rank-23 dataset uses the trace/transposed-output convention. In particular, \(W\) is stored in a transposed output encoding compared with the most naïve implementation of matrix multiplication.

From the dataset verifier, flattened indices are interpreted roughly as:

```text
i -> (i1, i2)
j -> (j1, j2)
k -> (k1, k2)
```

and the target entry is 1 exactly when

```text
(i2 == j1) and (i1 == k2) and (j2 == k1)
```

Otherwise it is 0.

Do not invent your own convention and then compare against dataset files directly. Either:

1. use the dataset's `verify.py` / `Scheme` loader;
2. implement exactly the same index convention; or
3. write a conversion layer and test it on many known schemes.

---

## 14. Minimal conceptual verifier

The exact verifier in the dataset checks equations equivalent to:

```python
residual = 0
for i in range(9):
    for j in range(9):
        for k in range(9):
            value = sum(
                U[term][i] * V[term][j] * W[term][k]
                for term in range(rank)
            )
            residual += abs(value - target[i, j, k])
```

For a valid scheme, this must be exactly zero using rational arithmetic.

In Python, use `fractions.Fraction` for exact rational verification. Do not trust `float32`, and do not treat `1e-12` error as proof.

---

## 15. Highest-value strategic insights

1. **The main open frontier is not integer coefficients.** The late-2026 \(\mathbb F_2\) result implies integer rank 23 is optimal if correct.
2. **Rational coefficients with even denominators are especially interesting.** They cannot be reduced modulo 2, so they are not blocked by that argument.
3. **Border rank is a trap.** Numerical rank-20/22 approximations may reflect degeneration rather than exact decompositions.
4. **The rank-23 dataset is a blessing and a curse.** It provides abundant exact positive examples, but a model can overfit rank-23 structure instead of escaping it.
5. **Hybrid methods are more promising than pure prediction.** Use the architecture to propose structure, then use exact optimization or symbolic methods to finish.
6. **Your model should optimize the tensor, not merely matrix-product accuracy.** The tensor residual is the complete invariant of the bilinear algorithm.
7. **Novelty is subtle.** A new-looking scheme may be equivalent to a known scheme under symmetry. Compute rank patterns and other invariants before claiming novelty.
8. **Exact verification is non-negotiable.** A neural loss curve is evidence, not mathematics.

---

## 16. Recommended first two weeks of work

### Days 1–2: replication

- Create the tensor.
- Load the rank-23 dataset.
- Verify schemes exactly.
- Write visualization tools for \(U,V,W\), sparsity, coefficient histograms, and rank patterns.

### Days 3–5: baseline training

- Implement direct tensor-residual optimization for \(r=23\).
- Reproduce recovery of a known decomposition from a perturbed initialization.
- Compare random initialization versus dataset-initialized training.

### Days 6–8: architecture curriculum

- Train on \(2\times2\), small rectangular cases, and rank-23 denoising.
- Add permutation-invariant or term-set handling.
- Add gauge normalization.

### Days 9–11: population search

- Run a diverse population of rank-22 continuous searches.
- Track residual distributions and coefficient blow-up.
- Compare with MatMulNet/GradALS-style baselines.

### Days 12–14: exactification experiments

- Take the best numerical candidates.
- Test rational reconstruction and exact verification.
- If candidates collapse or diverge, analyze whether this is border-rank behavior.

---

## 17. Key reading order

1. **Start here:** Perminov dataset paper — <https://arxiv.org/abs/2611.31155>
2. Tensor definitions and mathematical context: Bläser survey — <https://theoryofcomputing.org/articles/gs005/gs005.pdf>
3. AlphaTensor for RL formulation — <https://www.nature.com/articles/s41586-022-05172-4>
4. MatMulNet for neural continuous optimization — <https://arxiv.org/html/2602.21797>
5. Heule–Kauers–Seidl for SAT/search methods — <https://arxiv.org/abs/1905.10192>
6. Tomar \(\mathbb F_2\) result — <https://arxiv.org/abs/2610.11823>
7. Ivanov all-fields lower-bound repository — <https://github.com/AIV5/mmrank21>
8. Laderman original paper — <https://doi.org/10.1090/S0002-9904-1976-13988-2>

---

## 18. One-sentence mission statement

> Train the architecture to understand and search the manifold of exact bilinear matrix-multiplication algorithms well enough to either produce an exact rank-22 decomposition of the \(3\times3\) matrix-multiplication tensor or generate mathematically rigorous evidence explaining why none exists.

---

## 19. Immediate next experiment

The first experiment I would run is not rank 22 directly. It is:

1. load 1,000 diverse rank-23 schemes;
2. delete or corrupt one term;
3. train the architecture to repair the exact tensor residual;
4. compare its success rate against random restart, gradient descent, alternating least squares, and MatMulNet-style training.

If the architecture cannot outperform baselines on rank-23 repair, it is not ready for rank-22 discovery. If it can, you have a real reason to escalate.
