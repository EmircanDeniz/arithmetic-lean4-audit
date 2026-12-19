# Line-Locked Structural Map of `project-11` (`abc` & Witt Vector Vanishing Core)

`project-11` (`3,435` `.lean` files, `482,646` LOC) contains five proved Diophantine formalizations (`AbcInequalityRationals`, `EffectiveRoth`, `EffectiveSubspace`, `MordellPlaneCurves`, and `ClassGroupsAndFields`), each stripped of comments and systematically alpha-renamed into six-digit identifiers (`M*`, `w*`, `v*`).

Tracing the active dependency cone of `Statements.AbcInequalityRationalsProved` (`2,511` files, `324,565` LOC) from its public bridge down to its algebraic-geometric kernel reveals:
1. An exact `rfl` Rosetta dictionary linking public definitions to internal namespace `w351061` and proof namespace `w439130`.
2. **Two unadvertised companion theorems** proved in `src/P/M51623.lean` alongside the published rational `abc` statement — including an explicit uniform triple-logarithmic sub-epsilon `abc` bound over `ℕ` and a height-2 exponential tower bound over degree-`d` number fields.
3. A **characteristic-`p` Witt vector vanishing engine** (`src/P/M56484.lean` and `w357961.w560388`) that lifts integer tuples `ℤ → W_p(K)` and forces vanishing along an inductive weighted-degree submodule filtration (`null`).

---

## 1. Public Statement to Internal Proof Spine

```text
src/Statements/AbcInequalityRationals.lean          (Public human-readable statement)
  └── src/Statements/AbcInequalityRationalsProved.lean  (Definitional `rfl` bridge -> w439130.w398142)
        └── src/P/M51623.lean                       (Top-level proof assembly: proves 3 abc theorems)
              ├── src/P/M95433.lean                 (Deduces abc bounds from Witt vanishing predicate v285448)
              │     ├── src/P/M23522.lean           (Defines w773498, w704086 [triple-log], w523620 [deg-d])
              │     └── src/P/M56484.lean           (Characteristic-p Witt vector vanishing engine: null, v285448, w763284)
              │           ├── src/P/M71008.lean     (Normalized relative finrank functional w850890)
              │           ├── src/P/M52671.lean     (Submodule lattice AST size & subadditivity)
              │           └── src/P/M58801.lean     (Char-p MvPolynomial Frobenius maps & derivation ideals D p K I R)
              ├── src/P/M02305.lean                 (Instantiates w457980 : w779380 w885786 via 24 parameter witnesses)
              └── src/P/M98521.lean                 (Proves lift witness w323943 : E.w969710.w734085 across 59 imports)
```

### Definitional (`rfl`) Rosetta Table (`AbcInequalityRationalsProved.lean:L5-17`)

| Public Symbol (`AbcInequalityRationals.*`) | Internal Obfuscated Symbol | Defining File & Lines | Mathematical Definition |
| :--- | :--- | :--- | :--- |
| `AbcStatement.naturalRadical` | `_root_.w351061.w856042` | `src/P/M71087.lean:L9-10` | $\operatorname{rad}(m) = \prod_{p \in m.\text{primeFactors}} p$ |
| `AbcStatement.NaturalInequalityAt` | `_root_.w351061.w481361` | `src/P/M71087.lean:L11-13` | For coprime $a,b > 0$ with $a+b=c$: $c \le K \cdot \operatorname{rad}(abc)^{1+\varepsilon}$ |
| `AbcStatement.tower` | `_root_.w351061.w719260` | `src/P/M26075.lean:L7-10` | Iterated base-2 tower: $\text{tower}(0,x)=x$, $\text{tower}(h+1,x)=2^{\text{tower}(h,x)}$ |
| `AbcStatement.AbcInequality` | `_root_.w351061.w773498` | `src/P/M23522.lean:L11` | $\forall n \in \mathbb{N}$, `NaturalInequalityAt` at $\varepsilon = \frac{1}{n+1}$ with $K = \text{tower}(3, 12n+90)$ |
| *(Proof of `Statement`)* | `w439130.w398142` | `src/P/M51623.lean:L38` | `w873140.v942309.1` |

---

## 2. Two Unadvertised Companion Theorems in `src/P/M51623.lean`

While `src/Statements/AbcInequalityRationalsProved.lean` exports only the first projection `w398142 := w873140.v942309.1`, inspecting `src/P/M51623.lean:L28-43` and `src/P/M23522.lean:L11-17` shows that the formalization simultaneously proves two stronger / broader results that are never re-exported in `project-11/src/Statements/`:

### 2.1 Uniform Triple-Logarithmic `abc` Bound (`w439130.w319647 : w351061.w704086`)
- **Proposition (`src/P/M23522.lean:L13-15`):**
  ```lean
  def w704086 : Prop := ∀ a b c : ℕ, 0 < a → 0 < b → a.Coprime b → a + b = c → 4 ≤ c →
    78 < Real.logb 2 (Real.logb 2 (Real.logb 2 c)) →
    Real.log c - Real.log (w856042 (a * b * c)) ≤ 12 * Real.log c / (Real.logb 2 (Real.logb 2 (Real.logb 2 c)) - 78)
  ```
- **Mathematical Form:** For all coprime positive integers $a + b = c \ge 4$ satisfying $\log_2 \log_2 \log_2 c > 78$,
  $$\log c - \log \operatorname{rad}(abc) \le \frac{12 \log c}{\log_2 \log_2 \log_2 c - 78}.$$
- **Proof Term (`src/P/M51623.lean:L28, L40`):** Proved jointly in `w873140.v942309 : w351061.w773498 ∧ w351061.w704086` (via `w873140.w053171` in `src/P/M95433.lean:L44-50`) and projected at line 40 as `theorem w319647 : w351061.w704086 := w873140.v942309.2`.

### 2.2 Height-2 Tower Number-Field Bound (`w439130.w230949 : w351061.w523620`)
- **Proposition (`src/P/M23522.lean:L17`):**
  ```lean
  def w523620 : Prop := ∀ d t : ℕ, w588642 d (1 / (t + 1)) (w719260 2 (2500 * 2 ^ d * (t + 2)) : ℕ)
  ```
- **Mathematical Form:** Uniform degree-$d$ number-field `abc` inequality at $\varepsilon = \frac{1}{t+1}$ with an explicit **height-2** exponential tower constant $\text{tower}(2, 2500 \cdot 2^d \cdot (t+2)) = 2^{2^{2500 \cdot 2^d (t+2)}}$.
- **Proof Term (`src/P/M51623.lean:L42-43`):** Proved via `w873140.w330295` (`src/P/M95433.lean:L52-55`).

---

## 3. Characteristic-`p` Witt Vector Vanishing Engine (`src/P/M56484.lean`)

In `src/P/M95433.lean:L40-50`, both rational `abc` theorems (`w773498` and `w704086`) and the degree-$d$ number-field theorem (`w523620`) factor through a single bridge theorem:

```lean
theorem w586686 : w564828.w877623 v285448 (w761092 w257939)
```

which discharges the existence of uniform bounds `(J₀, Q)` for the predicate **`w439130.v285448`** defined in **`src/P/M56484.lean`**.

### 3.1 Core Objects in `src/P/M56484.lean` (121 Lines, `fan_in = 23`)

| Symbol | Location | Role in the Vanishing Engine |
| :--- | :--- | :--- |
| `v023688` | `src/P/M56484.lean:L15` | Archimedean logarithmic height on $\mathbb{Z}$: `Real.log (max 1 \|(x : ℝ)\|)` |
| `v665907 k Q J F` | `src/P/M56484.lean:L90` | Bounded integer polynomial predicate on `F : MvPolynomial ι ℤ`: `F.totalDegree ≤ k` and `∀ a, Q * v023688 (F.coeff a) ≤ J` |
| `w317477` | `src/Q/M32042.lean:L41-42` | Length-$n$ Witt vector of polynomial indeterminates: `WittVector.mk p (fun j => X (i, j))` |
| `w664217` | `src/P/M36453.lean:L89` | Canonical lift of integer points into Witt vectors: `fun l => (y l : WittVector p K)` |
| `w271546` / `w360719` | `src/P/M36453.lean:L43-45` | Weighted-support `Submodule K (MvPolynomial (v973332 dep) K)` truncations (`≤ γ` and `≥ γ` under weight `v957260 p ω`) |
| `w199037` | `src/P/M58801.lean:L18` | Frobenius-powered `0`-th Witt coordinate algebra map: `aeval (fun l => (w317477 p dep K l).coeff 0 ^ p ^ (dep l - 1))` |
| `w783971` | `src/P/M56484.lean:L82-83` | Image submodule under Witt evaluation `(ev K (fun _ : κ => n) r).toLinearMap` of the `(1, k)` weighted polynomial band |
| **`null`** | `src/P/M56484.lean:L84-88` | Inductive $s$-step `Submodule K` filtration intersecting weighted-degree bands `w271546 p _ K τ (γ j)` with ideals generated by auxiliary divisor factors `U j f`, `w783971`, and the prior step `null ... j` |
| **`v285448`** | `src/P/M56484.lean:L92-103` | **Integer Witt-Vector Vanishing Proposition:** Given $z : \iota \to \mathbb{Z}$ of bounded height (`v023688 (z l) ≤ τ l * J`), vanishing relations $\rho_i(z)=0$, pairwise coprime auxiliary evaluations $u_{j,f}(z)$ whose weighted log-heights sum to at least $\gamma_j + 1/k$, and $M \ne 0$ with $\log|M| \le k J$, there exists a prime $p > k$ with $p \nmid M$ such that **every** polynomial $F$ in step $s$ of the `null` filtration vanishes identically at the Witt-lifted point `w664217 p K z` |
| **`w763284`** | `src/P/M56484.lean:L106-121` | **Degree-$d$ Number-Field Generalization:** Extends `v285448` to `z : ι → 𝓞 F` (`finrank ℚ F = d`), producing a prime $p > k$ ($p \nmid M$) and $d$ ring homomorphisms $\sigma_i : \mathcal{O}_F \to W_p(K)$ satisfying the norm product identity $\prod_{i=1}^d \sigma_i(x) = \operatorname{Norm}_{\mathbb{O}_F/\mathbb{Z}}(x)$ in $W_p(K)$ and vanishing on `null` |

### 3.2 Three Direct Pillars Below `src/P/M56484.lean`

1. **`src/P/M71008.lean` (Normalized Relative Dimension in `w357961.w560388`):**
   - Defines `w128737` (lifting `ZMod (p ^ n)` tuples into `WittVector p K` via `w664217`) and the relative finite-rank increment functional (`L80-81`):
     ```lean
     def w850890 {K V : Type} [Field K] [AddCommGroup V] [Module K V] (A B : Submodule K V) : ℝ :=
       (Module.finrank K ↥(A ⊔ B) : ℝ) - Module.finrank K B
     ```
     normalized by ambient `Module.finrank` in `w375464` (`L83-85`).
2. **`src/P/M52671.lean` (Submodule Lattice Expression Calculus in `w357961.w560388.w779380`):**
   - Defines syntactic lattice complexity `w756867` over `atom | sup | inf` trees (`w689164 α`, `L104-107`) and proves subadditivity inequalities `w725146` / `w191230` (`L128-135`) on `⊔` and `⊓`.
3. **`src/P/M58801.lean` (Characteristic-$p$ Frobenius & Hasse–Schmidt Derivation Ideals in `w357961.w560388.w846893`):**
   - Connects truncated Witt-vector depth shifts `w401531` and `w199037` via `WittVector.iterate_frobenius_coeff` (`L167-176`) and tracks differential ideal gradings `D p K I R ∈ w652669 p (c + v957260 p 1 I) Q` (`L158-164`).

---

## 4. Universal Cross-Project Spine (`src/P/M33067.lean`)

Across all 15 projects in the archive (`project-01` .. `project-13`, `project-zeros`, and `project-zilber-pink`), `71` files (`5,131` LOC) are byte-for-byte identical. The largest structure in this universal intersection (`108` lines within the `194`-line module `src/P/M33067.lean`) is **`w357961.v810778.w478944`**:
- Packages three multi-scale natural-number parameter records (`w016332`, `w142268`, and the 63-field record `v037641`) enforcing over 70 coupled exponential scale inequalities (including base threshold `10 ^ 8 ≤ P.T` at `L123`, dyadic divisibility `P.no ∣ 2 ^ (P.l + 1)` at `L94`, and polynomial exponent `( ... ) ^ 1030 ≤ P.w972207` at `L129`).

---

## 5. Five-Theorem Cone Decomposition Within `project-11`

All five proved statements in `project-11` share an identical **`2,509`-file (`324,499`-LOC) universal proof core** (`w357961`: `1,984` files; `w403962`: `240` files; `w439130`: `203` files; `w548559`: `27` files; `w552359`: `14` files). Notably, `AbcInequalityRationals` *is* that universal core (adding zero exclusive proof files beyond its two `src/Statements/` modules), and the remaining four Diophantine results sit directly atop it as thin deductive extensions:

| Statement Bridge Module | Transitive `.lean` Files | Transitive LOC | Exclusive Files Above `2,509`-File Core | Exclusive LOC | Primary Internal Proof Target |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `src/Statements/AbcInequalityRationalsProved.lean` | 2,511 | 324,565 | **2** (`Statements` only) | **66** | `P.M51623` (`w439130.w398142`) |
| `src/Statements/EffectiveRothProved.lean` | 2,564 | 332,720 | **44** (`w403962`: 42, `Statements`: 2) | **7,486** | `P.M45653` (`w403962.w926509.w958262`) |
| `src/Statements/MordellPlaneCurvesProved.lean` | 2,696 | 353,145 | **179** (`w403962`: 158, `w563048`: 13, `w439130`: 6) | **28,453** | `P.M57993` |
| `src/Statements/EffectiveSubspaceProved.lean` | 2,716 | 363,673 | **183** (`w403962`: 176, `w439130`: 5, `Statements`: 2) | **37,662** | `P.M82230` |
| `src/Statements/ClassGroupsAndFieldsProved.lean` | 3,011 | 408,197 | **493** (`w403962`: 461, `w439130`: 19, `w351061`: 4) | **82,963** | `P.M17999` |
| **Union (`project-11` full repository)** | **3,435** | **482,646** | — | — | — |

### Live Build Timings (Single Run, `leanprover/lean4:v4.34.1`, 8 vCPU Cloud VM, Mathlib Cache `8,908` Files)

- `lake build Statements.AbcInequalityRationals` (**statement-only module, importing only `Mathlib`**): `8,924 / 8,924` jobs (`30.95s` wall, `2.1 GiB` RAM via `free -h`).
- `lake build P.M56484`: **`9,823 / 9,823` jobs** in **`21m 39.29s` wall** (`123m 44.15s` user + `14m 48.56s` sys, `5.71×` `user/wall` / `6.40×` `(user+sys)/wall`, **`2.8 GiB` observed RAM via `free -h`**; leaf timings: `P.M52671` `5.2s`, `P.M71008` `4.1s`, `P.M56484` `11.0s`).
- `Statements.AbcInequalityRationalsProved` was **not** compiled in this run.

