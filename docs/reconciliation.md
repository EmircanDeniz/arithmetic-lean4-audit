# Reconciliation Against MIT (`AndrewVSutherland/alpoge-anon-claude`) Counts

## 1. Archive-Wide File Count: `100,481` vs. `100,327` (`Δ = 154` files)

Exact equality:

```text
100,481 scanned .lean files = 100,327 MIT modules + 154 unimported .lean files
```

Cross-checking against MIT's `names/unimported-files.tsv` confirms **exactly 154 data rows**, all with extension `.lean` (none are `lakefile` / `.toml` / `.json`):

| Category | Count | Projects |
| :--- | ---: | :--- |
| `src/Main.lean` / `src/Main2.lean` barrel files | **17** | `project-01`..`project-13` (`13` `Main.lean` + `3` `Main2.lean` in `02`, `05`, `06`) + `project-zilber-pink` (`1` `Main.lean`) |
| Unimported library files (`project-zeros`) | **117** | `14-l-function-zeros` |
| Unimported library files (`project-zilber-pink`) | **20** | `15-zilber-pink` (`21` total rows minus `src/Main.lean`) |
| **Total unimported `.lean` files** | **154** | **Matches `100,481 - 100,327 = 154` exactly** |

*Note on line sum (`14,588,931 - 14,577,554 = 11,377` lines):* The full raw tarballs are not retained locally, so the per-file line sum of the 154 unimported `.lean` files has not yet been independently totaled on disk.

---

## 2. `project-11` `AbcInequalityRationals` Cone: `2,509` vs. `2,511` (`Δ = 2` files / `66` lines)

Exact equality:

```text
2,509 internal proof-core files + 2 Statements files = 2,511 files
324,499 internal proof-core LOC + 66 Statements LOC = 324,565 LOC
```

Verified directly on the unmodified `project-11` statement files:

| File | `splitlines()` | `count('\n')` | Ends with `\n` |
| :--- | ---: | ---: | :--- |
| `src/Statements/AbcInequalityRationals.lean` | `49` | `49` | `True` |
| `src/Statements/AbcInequalityRationalsProved.lean` | `17` | `17` | `True` |
| **Sum** | **`66`** | **`66`** | — |
