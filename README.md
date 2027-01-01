<div align="center">

# $\mathrm{GL}_n$

### Langlands reciprocity, Ramanujan–Selberg, grand Riemann,<br>and automorphy for motives — formalised in Lean 4

**A standalone mirror of [`constantterm/gln`](https://github.com/constantterm/gln)** · Apache-2.0

`Lean 4.34.1` · `Mathlib` · `3,858 checked names` · `3 permitted axioms`

</div>

---

> *12/25/66–12/25/26, anonymous. Langlands reciprocity, Ramanujan, Selberg, etc.
> for $\mathrm{GL}_n$ over number fields, algebraicity of $\lambda = 1/4$ Maass
> forms, grand Riemann, Riemann and automorphy for motives, Fontaine–Mazur for
> abelian varieties, etc. may be found in [`Challenge.lean`](Challenge.lean).
> Eclectic fun, too: cusp forms as covers, and play with anabelian reciprocity.*
>
> — the original README, preserved verbatim

## What this repository is

This is a large Lean 4 formalisation built around one idea: **state the
theorems first, in one place, and make the proof answer to the statement.**

[`Challenge.lean`](Challenge.lean) (~1.9 MB) is that statement layer. It
declares the definitions and the headline results — Langlands reciprocity for
$\mathrm{GL}_n$ over number fields, the Ramanujan and Selberg conjectures,
the grand Riemann hypothesis, Riemann and automorphy for motives,
Fontaine–Mazur for abelian varieties, and more — without asking the reader
to trust how they were proved.

The rest of the tree is the proof: some fifteen top-level libraries covering
automorphic forms, Galois representations, motives, $p$-adic Hodge theory,
anabelian geometry, and the supporting infrastructure (`ForMathlib/`) that a
formalisation at this scale needs.

This repository is a **mirror**. Authorship is anonymous and belongs to the
original project, [`constantterm/gln`](https://github.com/constantterm/gln);
nothing here claims otherwise. It is kept standalone so the code can be read,
built, and checked exactly as published, under the same Apache-2.0 licence.

## Headline results

The principal declarations live in `Results.*` and are listed first in
[`comparator.json`](comparator.json). Among them:

| Declaration | Content |
|---|---|
| `Results.ramanujan_selberg` | Ramanujan and Selberg conjectures |
| `Results.grandRiemann` | Grand Riemann hypothesis |
| `Results.riemannForMotives` | Riemann hypothesis for motives |
| `Results.automorphyOfMotives` | Automorphy of motives |
| `Results.galois_to_automorphic` | Galois $\to$ automorphic direction of reciprocity |
| `Results.automorphic_to_galois` | Automorphic $\to$ Galois direction of reciprocity |
| `Results.functoriality_all_representations` | Functoriality for all representations |
| `Results.eigenvalueOneQuarter` | Algebraicity at $\lambda = 1/4$ (Maass forms) |
| `Results.cusp_forms_are_covers` | Cusp forms as covers |
| `Results.section_conjecture_theorem` | Section conjecture (anabelian reciprocity) |
| `Results.p_curvature_theorem` | $p$-curvature conjecture |
| `Results.weight_monodromy_theorem` | Weight–monodromy |
| `Results.hasse_weil_smooth_proper` | Hasse–Weil for smooth proper varieties |

The full list — 3,858 names, including every auxiliary declaration the
headline results depend on — is in `comparator.json`.

## How verification works

Trust here is meant to be mechanical, not social. The architecture separates
three things that are usually tangled together:

1. **The challenge** — `Challenge.lean` states what is claimed.
2. **The solution** — `Results.All` and the libraries behind it prove it.
3. **The comparator** — [`comparator.json`](comparator.json) binds the two:
   it names the challenge module (`Challenge`), the solution module
   (`Results.All`), every theorem name that must match, and the only axioms
   permitted in the final proof terms:

   ```json
   "permitted_axioms": ["propext", "Quot.sound", "Classical.choice"]
   ```

   Those are Lean's three standard axioms. No `sorryAx`, no project-specific
   axioms: a proof that smuggles in an extra assumption fails the comparison.

A checker therefore does not need to read the proof, trust the author, or
re-run the elaboration that produced it. It needs to confirm that the proof
terms check against the challenge statements using only the permitted axioms.
That is the whole point of the layout — and the part worth studying even if
you never read a line of the mathematics.

> **A note on reading claims.** A green comparator proves that the formal
> statements in `Challenge.lean` follow from the permitted axioms. Whether
> those formal statements faithfully capture the classical conjectures they
> are named after is a separate, mathematical question — the definitions
> audit — and no kernel can answer it for you. Read the definitions before
> quoting the headlines.

## Repository map

| Path | What is in it |
|---|---|
| [`Challenge.lean`](Challenge.lean) | The statement layer: definitions and headline theorems |
| `Results/` | The headline results (`Results.All` is the solution module) |
| `AutomorphicForms/` | Automorphic forms and representations |
| `Reciprocity/` | Langlands reciprocity |
| `Functoriality/` | Functoriality and transfers |
| `ArtinConjecture/` | Artin conjecture and related results |
| `Motives/` | Motives, weights, realisations |
| `PadicHodgeTheory/` | $p$-adic Hodge theory, period rings |
| `PCurvature/` | $p$-curvature |
| `AbelianVarieties/` | Abelian varieties, Fontaine–Mazur |
| `AlgebraicGeometry/` | Curves, abelian schemes, geometric infrastructure |
| `AnabelianGeometry/` | Section conjecture and anabelian reciprocity |
| `AbcConjecture/` | $abc$-related foundations |
| `ZilberPink/` | Zilber–Pink |
| `GaussianModel/` | Gaussian model constructions |
| `ForMathlib/` | General-purpose lemmas in Mathlib style |
| [`comparator.json`](comparator.json) | Challenge/solution binding, theorem names, permitted axioms |
| [`lakefile.toml`](lakefile.toml) | Build graph: staged libraries, default targets `Top`–`Top8` |
| [`lean-toolchain`](lean-toolchain) | `leanprover/lean4:v4.34.1` |

The build graph is staged (`s0_L0`, `s3_L0`, … in `lakefile.toml`) so that
libraries elaborate in dependency order with the heartbeat and stack settings
each stage needs, rather than as one monolithic target.

## Building

Requirements: [elan](https://github.com/leanprover/elan) (the toolchain is
pinned in `lean-toolchain`) and enough disk and memory for Mathlib plus a
formalisation of this size. Mathlib is pinned to a fixed revision in
`lakefile.toml`; do not bump it casually — the code is written against that
revision.

```bash
git clone https://github.com/themythofsisyphusjayant/gln.git
cd gln
lake exe cache get   # fetch Mathlib build cache
lake build           # default targets Top … Top8
```

Expect a long build. Individual libraries can be built by target name from
`lakefile.toml` if you only need one part of the tree.

## How to read it

- **For the claims:** start and end with `Challenge.lean`. Everything the
  project asserts is stated there.
- **For the verification design:** read `comparator.json` next, then ask what
  a checker must trust — the answer is meant to be: the kernel, three axioms,
  and the definitions.
- **For the mathematics:** enter through `Results/`, pick a headline
  declaration, and follow its dependencies down into the libraries above.
- **For the eclectic parts:** cusp forms as covers
  (`Results.cusp_forms_are_covers`) and the anabelian material
  (`AnabelianGeometry/`, `Results.section_conjecture_theorem`) are, as the
  original README says, fun too.

## Provenance and licence

- Original project: [`constantterm/gln`](https://github.com/constantterm/gln),
  anonymous, dated 12/25/66–12/25/26 in its own README.
- This repository: a standalone mirror, kept for reading, building, and
  independent checking.
- Licence: [Apache-2.0](LICENSE), as in the original.

Issues about the mathematics or the formalisation belong with the original
project; issues about this mirror (sync, build, documentation) belong here.
