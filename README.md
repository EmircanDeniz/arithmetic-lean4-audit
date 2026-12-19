# Descriptive Statistics & Structural Map of the 14.59M-LOC Lean 4 `Arithmetic` Archive

Quantitative descriptive statistics, cross-project SHA-256 deduplication (`100,481` → `39,600` byte-unique files), source-text tactic & metaprogramming counts across `6,004,532` LOC in SHA-256-unique files, definitional (`rfl`) Rosetta index, and `Lean v4.34.1` build timings for the 15-project `Arithmetic` formalization archive (`https://math.mit.edu/~drew/alpoge-anon-claude/source/`, officially known as the **Alpöge–Anonymous–Claude** release).

## Scope & Limitations

- **No Mathematical Soundness or Statement-Fidelity Verification:** This repository does **not** independently verify mathematical correctness, statement fidelity, or full proof-closure soundness in the Lean kernel.
- **Source-Text Counts, Not Kernel Guarantees:** All hazard counts (`0` `sorry`, `0` `admit`, `0` `native_decide`, etc.) are **regex counts over comment/string-masked source text**, not Lean kernel checks. For independent multi-kernel verification logs and proof closures, see MIT's official verification pages at <https://math.mit.edu/~drew/alpoge-anon-claude/>.
- **Counting Scripts Not Included:** The raw-archive scanning scripts are not included in this repository, so the aggregate statistics below cannot be reproduced solely from the shell commands listed in Section 5.
- **Partial Local Builds:** On `project-11`, `Statements.AbcInequalityRationals` (statement-only, importing only `Mathlib`), `P.M23522`, and `P.M56484` were compiled; **`Statements.AbcInequalityRationalsProved` was not compiled** in our recorded run, and no `#print axioms` kernel log (`docs/axioms-project11.log`) is committed here.

> **Context & Related Upstream Releases:** For a full identifier-renamed edition and interactive dependency browser, see Andrew V. Sutherland's [`AndrewVSutherland/alpoge-anon-claude`](https://github.com/AndrewVSutherland/alpoge-anon-claude); for a streamlined single-tree human-readable rewrite, see Luke Sernau's [`lsernau/abc-lean`](https://github.com/lsernau/abc-lean).

---

## 1. Archive Provenance & Environment

| Field | Verified Value |
| :--- | :--- |
| Upstream Source | `https://math.mit.edu/~drew/alpoge-anon-claude/source/` (`Arithmetic_part1of14.tar.gz` .. `Arithmetic_part14of14.tar.gz`) |
| SHA-256 Manifest | [`SHA256SUMS.txt`](./SHA256SUMS.txt) (14 tarballs; `0` diffs vs. MIT `original/tarballs.sha256` — see [`docs/crosscheck.md`](./docs/crosscheck.md)) |
| Lean Toolchain | `leanprover/lean4:v4.34.1` |
| Mathlib Revision | `d13f23b723b8a846827a245b89c10fc7d3f11612` (`8,908` precompiled `.olean` cache files) |
| Projects Unpacked | `15` (`project-01` .. `project-13`, `project-zeros`, `project-zilber-pink`) |
| MIT Reconciliation | [`docs/reconciliation.md`](./docs/reconciliation.md) (`100,481` `.lean` files = `100,327` MIT modules + `154` unimported `.lean` files) |

---

## 2. Counting Definitions

- **LOC (line count):** Counted by streaming line iteration (`enumerate(f, start=1)` in UTF-8 with replacement), which includes blank lines and any final line lacking a trailing `\n`. It can differ slightly from `wc -l` on files without a trailing newline.
- **Top-level declaration:** Matched by a line-anchored regex on comment/string-masked code at indentation `≤ 2` (keywords `theorem`, `lemma`, `def`, `axiom`, `structure`, `opaque`, `abbrev`, `inductive`, `class`, `instance`). This is a lightweight lexical scan, not a full Lean 4 parser/AST.
- **Hazard & tactic counts:** Matched by word-boundary regexes strictly on masked code (nested `/- ... -/` block comments, `--` line comments, `"..."` strings, and `'x'` character literals stripped first). They reflect source-text occurrences, not kernel proof-term usage.
- **Barrel file:** Top-level aggregator file (`src/Main.lean`, `src/Main2.lean`) in a project.
- **Effective proof root:** A `src/Statements/*Proved*.lean` bridge file importing and discharging a published statement.
- **`DEAD%`:** Percentage of a project's `.lean` files unreachable from its barrel imports. Because the release trees are cleaned archives whose modules are wired to the published statements (and the `154` unimported files are tracked separately in MIT's `names/unimported-files.tsv`), `DEAD% = 0.0%` is structurally expected.

---

## 3. Headline Descriptive Statistics (Unmodified Raw Tarballs)

### 3.1 Raw Volume vs. SHA-256-Unique Files

| Metric | Raw Archive (15 Projects) | SHA-256-Unique Files | Difference & Duplication Rate |
| :--- | ---: | ---: | :--- |
| `.lean` Source Files | `100,481` | **`39,600`** | `60,881` duplicate file copies (**`60.59%`** of raw files) |
| LOC (lines in those files) | `14,588,931` | **`6,004,532`** (LOC in SHA-256-unique files) | `8,584,399` extra LOC (**`58.84%`** of raw LOC) |
| Top-Level Declarations | `1,142,835` | — | Regex count across raw archive |
| Comment Lines (`--` or `/- -/`) | `0` | **`0`** | Zero comment lines detected across all `39,600` SHA-256-unique files |

> **Note on a 406-line internal delta:** `14,588,931 - 6,004,532 = 8,584,399` total extra LOC across duplicate files. An earlier summary field (`cross_project_extra_loc`) recorded `8,583,993` — a difference of **`406` lines** (`0.0028%` of raw LOC; both round to `58.84%`). Because the 14 raw tarballs are not retained on disk here, the root cause (e.g. intra-project duplicate hashes vs. newline handling) has not yet been re-run with `wc -l`.

### 3.2 Source-Text Hazard & Metaprogramming Counts (`39,600` SHA-256-Unique Files)

- **Regex Hazard Counts (comment/string-masked text, NOT kernel-verified):** `0` `sorry`, `0` `admit`, `0` custom `axiom`, `0` `native_decide`, `0` `unsafe`, `0` `implemented_by`, `0` `extern`, and `0` `csimp`.
- **Metaprogramming Footprint:** `0` custom `elab` declarations; `40` `macro`, `2` `syntax`, and `2` `macro_rules` declarations (short local tactic aliases such as `pb` and `nb` wrapping `apply` + `omega` in `src/P/M32581.lean`).
- **Statement Layer (`119` `src/Statements/*.lean` files = `63` base/definition files + `56` `*Proved*.lean` bridges):**
  - Every base `<Conjecture>.lean` statement file imports **only `Mathlib`** (`10` companion `*Definitions.lean` adapter files import `P.M*` modules solely to map pure-Mathlib types to internal scheme/Shimura structures).
  - Option directives across `src/Statements/`: `autoImplicit false` (`87×`), `relaxedAutoImplicit false` (`84×`), `maxSynthPendingDepth 3` (`82×`), `smartUnfolding false` (`13×`), and bounded `maxHeartbeats` (`1,000,000` in `10` occurrences; `1,600,000` max in `2` occurrences).

### 3.3 Source-Text Tactic Counts Across `6,004,532` LOC in SHA-256-Unique Files

The proofs rely heavily on dense forward `have` chains closed by algebraic, simplification, and arithmetic automation tactics (`simp`, `linarith`, `nlinarith`, `omega`, `positivity`, `ring`, `norm_num`, `field_simp`, `decide` are all automation tactics). By contrast, general-purpose search/congruence tactics `aesop` (`17`) and `grind` (`303`) appear rarely:

| Tactic | Count (across `39,600` SHA-256-unique files) | Primary Role |
| :--- | ---: | :--- |
| `have` | **996,357** | Forward intermediate lemma stepping |
| `exact` | **377,819** | Direct term discharge |
| `simp` | **275,842** | Equational & simp-set automation |
| `obtain` | **240,119** | Existential / conjunction destructuring |
| `refine` | **196,441** | Partial proof-term construction with holes |
| `linarith` | **108,537** | Linear arithmetic automation over $\mathbb{Q}/\mathbb{R}$ |
| `omega` | **97,233** | Presburger arithmetic automation over $\mathbb{N}/\mathbb{Z}$ |
| `ring` | **71,912** | Commutative ring polynomial identity automation |
| `simpa` | **63,587** | Simplification automation closing hypothesis match |
| `positivity` | **62,521** | Sign / non-negativity automation |
| `norm_num` | **45,576** | Concrete numerical evaluation automation |
| `calc` | **35,824** | Transitive inequality / equality chains |
| `nlinarith` | **35,571** | Non-linear arithmetic automation |
| `rcases` | **29,350** | Recursive case splitting |
| `apply` | **27,097** | Backward rule application |
| `field_simp` | **15,830** | Denominator-clearing field automation |
| `gcongr` | **13,759** | Monotonicity / congruence relational stepping |
| `linear_combination` | **12,577** | Explicit certificate ring combinations |
| `decide` | **5,901** | Finite decidable proposition evaluation |
| `tauto` | **421** | Propositional tautology automation |
| `grind` | **303** | Congruence / E-matching automation |
| `aesop` | **17** | Best-first tree search automation |

---

## 4. Complete 15-Project Inventory & Cross-Project Overlap Architecture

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
| **SHA-256-Unique Files** | **39,600** | **6,004,532** | — | — | — | — |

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

## 5. Repository Contents & Build Notes

- **[`ABC_STRUCTURAL_MAP.md`](./ABC_STRUCTURAL_MAP.md)** — Line-locked structural map of `project-11` (`AbcInequalityRationals`), its `2,509`-file universal core (`+ 2` `Statements` files = `2,511` files / `324,565` LOC), two companion theorems in `src/P/M51623.lean` (`w319647`, `w230949`), and the characteristic-$p$ Witt vector vanishing engine (`src/P/M56484.lean`).
- **[`ROSETTA_STATEMENTS.md`](./ROSETTA_STATEMENTS.md)** — Cross-project index of `119` `src/Statements/*.lean` modules and `435` definitional (`rfl`) mappings.
- **[`SHA256SUMS.txt`](./SHA256SUMS.txt)** — Exact SHA-256 checksums for `Arithmetic_part1of14.tar.gz` through `Arithmetic_part14of14.tar.gz`.
- **[`verify_project11.lean`](./verify_project11.lean)** — Example `#print axioms` check file covering **`AbcInequalityRationals` (1 of 5 target theorems in `project-11`)** plus `w319647`, `w230949`, and `w873140.w794403`. `#check` is used on `Prop` definitions; `#print axioms` is applied only to proof theorems. **Not yet executed with a committed log in this repo.**
- **[`docs/reconciliation.md`](./docs/reconciliation.md)** — Reconciliation against MIT's `100,327`-module and `2,511`-file `AbcInequalityRationals` cone counts.
- **[`docs/crosscheck.md`](./docs/crosscheck.md)** — Exact diff between `SHA256SUMS.txt` and MIT's `original/tarballs.sha256`.
- **[`LICENSE`](./LICENSE)** — CC BY 4.0 for documentation; MIT for Lean snippet files.

### Observed Build Benchmarks (Single Run, 8 vCPU x86_64 Linux Cloud VM, `leanprover/lean4:v4.34.1`)

- **Environment:** 8 vCPU x86_64 Linux cloud VM (`50 GiB` RAM); exact CPU model string was not recorded.
- **Measurement:** Wall/CPU times from shell `time`; resident memory observed via `free -h` (**not** `/usr/bin/time -v` max-RSS). Each target was run **once** (`n = 1`) with the precompiled **Mathlib cache (`8,908` files)** fetched via `lake exe cache get`.
- **Scope note:** `Statements.AbcInequalityRationals` is the **statement-only module** (49 lines, importing only `Mathlib`), so its `8,924` jobs are almost entirely Mathlib cache replay rather than the `abc` proof. **`Statements.AbcInequalityRationalsProved` was not built** in this run.

| Target | Scope | Total Lake Jobs | Wall Time (`real`) | CPU Time (`user` + `sys`) | Parallelism | Observed RAM (`free -h`) |
| :--- | :--- | ---: | ---: | ---: | :--- | ---: |
| `Statements.AbcInequalityRationals` | Statement only (Mathlib only) | `8,924 / 8,924` | `30.95s` | — | — | `2.1 GiB` |
| `P.M23522` | `abc` + companion proposition defs | `8,927 / 8,927` | `24.80s` | — | — | `2.0 GiB` |
| `P.M56484` (`11.0s`; `P.M52671` `5.2s`, `P.M71008` `4.1s`) | Internal Witt vanishing core | `9,823 / 9,823` | `21m 39.29s` | `123m 44.15s` + `14m 48.56s` | `5.71×` `user/wall`; `6.40×` `(user+sys)/wall` | **`2.8 GiB`** |

### Reproduction Commands (Upstream Tarballs + Lake)

```bash
BASE="https://math.mit.edu/~drew/alpoge-anon-claude/source"
for i in $(seq 1 14); do curl -fLO "${BASE}/Arithmetic_part${i}of14.tar.gz"; done
sha256sum -c SHA256SUMS.txt
for i in $(seq 1 14); do tar -xzf "Arithmetic_part${i}of14.tar.gz"; done
cd Arithmetic/project-11
lake exe cache get
lake build P.M56484
# Optional full statement-proof closure (not built in our recorded run):
# lake build Statements.AbcInequalityRationalsProved
```
