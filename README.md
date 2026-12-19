# Quantitative Forensic Audit & Structural Map of the 14.59M-LOC Lean 4 `Arithmetic` Archive

Quantitative raw-archive forensics, cross-project SHA-256 deduplication (`100,481` → `39,600` unique files), global tactic & metaprogramming census across all `6,004,532` unique lines of code, definitional (`rfl`) Rosetta index, and low-memory (`2.8 GiB` RAM) `Lean v4.34.1` compilation benchmarks for the 15-project `Arithmetic` formalization archive (`https://math.mit.edu/~drew/alpoge-anon-claude/source/`).

> **Context & Related Upstream Releases:** For a full identifier-renamed edition and interactive dependency browser, see Andrew V. Sutherland's [`AndrewVSutherland/alpoge-anon-claude`](https://github.com/AndrewVSutherland/alpoge-anon-claude); for a streamlined single-tree human-readable rewrite, see Luke Sernau's [`lsernau/abc-lean`](https://github.com/lsernau/abc-lean). This repository provides an independent **raw-tarball quantitative audit** (exact byte-level deduplication ratios, `15×15` cross-project overlap matrix, global proof-tactic fingerprint across all `6.00M` unique LOC, line-locked `project-11` cone decomposition, and commodity-RAM build benchmarks on the unmodified upstream tarballs).

---

## 1. Archive Provenance & Environment

| Field | Verified Value |
| :--- | :--- |
| Upstream Source | `https://math.mit.edu/~drew/alpoge-anon-claude/source/` (`Arithmetic_part1of14.tar.gz` .. `Arithmetic_part14of14.tar.gz`) |
| SHA-256 Manifest | [`SHA256SUMS.txt`](./SHA256SUMS.txt) (14 tarballs) |
| Lean Toolchain | `leanprover/lean4:v4.34.1` |
| Mathlib Revision | `d13f23b723b8a846827a245b89c10fc7d3f11612` (`8,908` precompiled `.olean` cache files) |
| Projects Unpacked | `15` (`project-01` .. `project-13`, `project-zeros`, `project-zilber-pink`) |

---

## 2. Headline Quantitative Forensics (Unmodified Raw Tarballs)

### 2.1 Raw Volume vs. SHA-256 Unique Content (`58.84%` Cross-Project Duplication)

| Metric | Raw Archive (15 Projects) | Unique by File SHA-256 | Duplication / Delta |
| :--- | ---: | ---: | :--- |
| `.lean` Source Files | `100,481` | **`39,600`** | `60,881` duplicate file copies (`17,482` shared SHA-256 hashes) |
| Lines of Code (LOC) | `14,588,931` | **`6,004,532`** | `8,583,993` duplicate lines (**`58.84%`** of raw LOC) |
| Top-Level Declarations | `1,142,835` | — | Theorems, lemmas, defs, structures, classes, instances |
| Comment Lines (`--` or `/- -/`) | `0` | **`0`** | Zero comments across all `39,600` unique files |

### 2.2 Kernel, Metaprogramming & Option Hygiene (`39,600` Unique Files)

- **Zero Proof-Bypass Hazards:** `0` `sorry`, `0` `admit`, `0` custom `axiom`, `0` `native_decide`, `0` `unsafe`, `0` `implemented_by`, `0` `extern`, and `0` `csimp`.
- **Minimal Metaprogramming Footprint:** Zero custom `elab` declarations across the entire 6.00M-LOC unique corpus; only `40` `macro`, `2` `syntax`, and `2` `macro_rules` declarations (short local tactic aliases such as `pb` and `nb` wrapping `apply` + `omega` in `src/P/M32581.lean`).
- **Statement Layer Hygiene (`119` `src/Statements/*.lean` files = `63` base/definition files + `56` `*Proved*.lean` bridges):**
  - Every base `<Conjecture>.lean` statement file imports **only `Mathlib`** (`10` companion `*Definitions.lean` adapter files import `P.M*` modules solely to map pure-Mathlib types to internal scheme/Shimura structures).
  - Option directives across `src/Statements/`: `autoImplicit false` (`87×`), `relaxedAutoImplicit false` (`84×`), `maxSynthPendingDepth 3` (`82×`), `smartUnfolding false` (`13×`), and bounded `maxHeartbeats` (`1,000,000` in `10` occurrences; `1,600,000` max in `2` occurrences).

### 2.3 Global Tactic Fingerprint Across All `6,004,532` Unique LOC

Rather than relying on automated proof-search tactics (`aesop` appears only **`17` times** and `grind` **`303` times** in 6.00M unique lines), the proofs proceed almost entirely via dense forward `have` chains (~1 `have` per 6 lines of unique code) closed by algebraic and linear arithmetic decision procedures:

| Tactic | Count (across `39,600` unique files) | Primary Role |
| :--- | ---: | :--- |
| `have` | **996,357** | Forward intermediate lemma stepping |
| `exact` | **377,819** | Direct term discharge |
| `simp` | **275,842** | Equational & simp-set normalization |
| `obtain` | **240,119** | Existential / conjunction destructuring |
| `refine` | **196,441** | Partial proof-term construction with holes |
| `linarith` | **108,537** | Linear arithmetic over $\mathbb{Q}/\mathbb{R}$ |
| `omega` | **97,233** | Presburger arithmetic over $\mathbb{N}/\mathbb{Z}$ |
| `ring` | **71,912** | Commutative ring polynomial identities |
| `simpa` | **63,587** | Simplification closing hypothesis match |
| `positivity` | **62,521** | Strict/non-negative sign discharge |
| `norm_num` | **45,576** | Concrete numerical evaluation |
| `calc` | **35,824** | Transitive inequality / equality chains |
| `nlinarith` | **35,571** | Non-linear arithmetic preprocessing |
| `rcases` | **29,350** | Recursive case splitting |
| `apply` | **27,097** | Backward rule application |
| `field_simp` | **15,830** | Denominator clearing in fields |
| `gcongr` | **13,759** | Monotonicity / congruence relational stepping |
| `linear_combination` | **12,577** | Explicit certificate ring combinations |
| `decide` | **5,901** | Finite decidable propositions |
| `tauto` | **421** | Propositional tautologies |
| `grind` | **303** | Congruence / E-matching automation |
| `aesop` | **17** | Best-first tree search automation |

---

## 3. Complete 15-Project Inventory & Cross-Project Overlap Architecture

| Project | `.lean` Files | Total LOC | `src/Statements/` Files | Effective Proof Roots | Statement Cone Coverage | Barrel Unreachable (`DEAD%`) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `project-zilber-pink` | 12,611 | 1,886,881 | 6 | 3 | 99.9% | 0.0% |
| `project-01` | 13,129 | 1,881,898 | 11 | 6 | 100.0% | 0.0% |
| `project-02` | 11,459 | 1,642,304 | 14 | 5 | 100.0% | 0.0% |
| `project-04` | 7,806 | 1,177,322 | 8 | 4 | 100.0% | 0.0% |
| `project-03` | 8,043 | 1,145,993 | 20 | 9 | 100.0% | 0.0% |
| `project-05` | 7,093 | 1,044,790 | 10 | 5 | 100.0% | 0.0% |
| `project-zeros` | 6,525 | 927,579 | 7 | 7 | 99.0% | 0.0% |
| `project-06` | 6,154 | 798,337 | 7 | 3 | 100.0% | 0.0% |
| `project-08` | 4,667 | 651,473 | 7 | 3 | 100.0% | 0.0% |
| `project-07` | 4,787 | 641,402 | 7 | 4 | 100.0% | 0.0% |
| `project-09` | 4,236 | 638,837 | 2 | 1 | 100.0% | 0.0% |
| `project-12` | 3,283 | 623,017 | 2 | 1 | 100.0% | 0.0% |
| `project-10` | 4,077 | 547,413 | 4 | 2 | 100.0% | 0.0% |
| `project-13` | 3,176 | 499,039 | 4 | 2 | 100.0% | 0.0% |
| `project-11` | 3,435 | 482,646 | 10 | 5 | 100.0% | 0.0% |
| **Total (Raw)** | **100,481** | **14,588,931** | **119** | **60** | — | **0.0%** |
| **Unique (SHA-256)** | **39,600** | **6,004,532** | — | — | — | — |

### Three-Tier Shared Core

1. **Universal `15/15` Core (`71` byte-identical files, `5,131` LOC):** Present in every project, anchored by the 194-line multi-scale parameter inequality bundle `w357961.v810778.w478944` (`src/P/M33067.lean:L88-194`).
2. **Diophantine `13/15` Core (`2,012` byte-identical files):** Shared across `project-01` .. `project-13` (plus `25` files in `14/15` projects).
3. **ERH ↔ Zilber–Pink Shared Engine (`2,484` byte-identical files, `340,936` LOC):** Shared between `project-zeros` and `project-zilber-pink`, concentrated in namespaces `w357961` (`27,727` decls), `w883580` (`2,638`), and `v648205` (`1,162`).

### `15×15` Cross-Project Shared-LOC Matrix (`%` of Row Project's LOC Byte-Identical in Column Project)

```text
PROJ      p01  p02  p03  p04  p05  p06  p07  p08  p09  p10  p11  p12  p13 pzeros pzilbe
---------------------------------------------------------------------------------------
p01      100%  41%  46%  44%  32%  34%  21%  21%  30%  23%  15%  19%  15%     0%    33%
p02       47% 100%  37%  46%  52%  37%  26%  27%  35%  27%  17%  22%  17%     0%    14%
p03       76%  53% 100%  38%  40%  45%  40%  43%  31%  36%  24%  31%  24%     0%    25%
p04       70%  64%  37% 100%  55%  39%  43%  41%  52%  37%  24%  31%  23%     0%    16%
p05       58%  81%  44%  62% 100%  42%  42%  42%  56%  46%  27%  36%  26%     0%    13%
p06       79%  77%  65%  58%  55% 100%  58%  52%  45%  52%  35%  45%  35%     1%    36%
p07       62%  68%  72%  79%  69%  72% 100%  84%  61%  65%  43%  60%  43%     1%    17%
p08       61%  69%  75%  73%  68%  64%  82% 100%  61%  64%  43%  59%  42%     1%    16%
p09       89%  91%  56%  95%  91%  56%  62%  62% 100%  60%  41%  57%  43%     1%    13%
p10       78%  82%  74%  79%  88%  76%  76%  76%  70% 100%  51%  66%  50%     1%    22%
p11       57%  58%  58%  57%  57%  58%  57%  57%  55%  57% 100%  55%  55%     1%     3%
p12       56%  58%  57%  59%  60%  58%  61%  61%  58%  58%  43% 100%  44%     1%    13%
p13       56%  56%  55%  55%  55%  56%  55%  55%  55%  55%  53%  55% 100%     1%     4%
pzeros     1%   1%   1%   1%   1%   1%   1%   1%   1%   1%   1%   1%   1%   100%    37%
pzilbe    33%  12%  15%  10%   7%  15%   6%   6%   4%   6%   1%   4%   1%    18%   100%
```

---

## 4. Repository Contents

- **[`ABC_STRUCTURAL_MAP.md`](./ABC_STRUCTURAL_MAP.md)** — Line-locked structural anatomy of `project-11` (`AbcInequalityRationals`), documenting:
  - The **`2,509`-file (`324,499`-LOC) universal cone** shared by all five theorems in `project-11` (`AbcInequalityRationals` adds `0` exclusive proof files beyond its `2` `Statements` files; `EffectiveRoth` adds only `44` files / `7,486` LOC).
  - Two companion theorems proved in `src/P/M51623.lean` alongside rational `abc` (`w319647` uniform triple-logarithmic bound $\log c - \log\operatorname{rad}(abc) \le \frac{12\log c}{\log_2\log_2\log_2 c - 78}$, and `w230949` height-2 exponential tower bound over degree-$d$ number fields).
  - Line-locked breakdown of the characteristic-$p$ Witt vector vanishing engine (`src/P/M56484.lean`: `w664217`, `w783971`, inductive `null` filtration, `v285448`, `w763284`) and its three lower-layer pillars (`M71008.lean`, `M52671.lean`, `M58801.lean`).
- **[`ROSETTA_STATEMENTS.md`](./ROSETTA_STATEMENTS.md)** — Cross-project index of all `119` `src/Statements/*.lean` modules and `435` definitional (`rfl`) mappings between human-readable statement symbols and internal obfuscated identifiers (`w*` / `v*`).
- **[`SHA256SUMS.txt`](./SHA256SUMS.txt)** — Exact SHA-256 checksums for `Arithmetic_part1of14.tar.gz` through `Arithmetic_part14of14.tar.gz`.
- **[`verify_project11.lean`](./verify_project11.lean)** — Standalone Lean 4 `#print axioms` verification file checking `AbcInequalityRationals.Statement`, `w439130.w398142`, `w439130.w319647`, `w439130.w230949`, and `w439130.w873140.w794403`.

---

## 5. Commodity-RAM Mechanical Reproduction (`Lean v4.34.1`, `< 3 GiB` RAM)

All targets compile directly from the unmodified upstream MIT tarballs on an 8-core x86_64 Linux machine within **`2.8 GiB` peak resident RAM**:

```bash
# 1. Download and verify all 14 upstream tarballs
BASE="https://math.mit.edu/~drew/alpoge-anon-claude/source"
for i in $(seq 1 14); do
  curl -fLO "${BASE}/Arithmetic_part${i}of14.tar.gz"
done
sha256sum -c SHA256SUMS.txt

# 2. Extract into a single workspace
for i in $(seq 1 14); do
  tar -xzf "Arithmetic_part${i}of14.tar.gz"
done

# 3. Fetch precompiled Mathlib cache (8,908 files) and compile project-11 cones
cd Arithmetic/project-11
lake exe cache get
lake build Statements.AbcInequalityRationals
lake build P.M56484
lake build P.M51623

# 4. Verify foundational axioms in the Lean 4 kernel
cp ../../verify_project11.lean ./verify_project11.lean
lake env lean verify_project11.lean
```

### Observed Build Benchmarks (8-Core x86_64 Linux, `leanprover/lean4:v4.34.1`)

| Target | Jobs Compiled | Wall Time (`real`) | CPU Time (`user` + `sys`) | Peak Resident RAM |
| :--- | ---: | ---: | ---: | ---: |
| `Statements.AbcInequalityRationals` | `8,924 / 8,924` | `30.95s` | — | `2.1 GiB` |
| `P.M23522` (`abc` + companion propositions) | `8,927 / 8,927` | `24.80s` | — | `2.0 GiB` |
| `P.M56484` (`11s`; `P.M52671` `5.2s`, `P.M71008` `4.1s`) | `9,823 / 9,823` | `21m 39.29s` | `123m 44.15s` + `14m 48.56s` (~5.7× parallelism) | **`2.8 GiB`** |
