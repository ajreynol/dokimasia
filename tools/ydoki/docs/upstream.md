# What is brewing upstream

The other pages here read cvc5 at the pin, `40a4bb7e4`. This page reads cvc5
`main` at `027081b23c` (2026-12-08), which is 297 commits later, together with the
open pull requests listed that day. **Every candidate on both axes has moved, or
has work in review.** In the other direction, safe mode has also started
refusing more.

The figures in the tables below come from the same parent commands the other
pages use. They were run on a source snapshot of `main`, without a build, so
they are static. Because they come from `main` and not from the pin,
`scripts/cvc5.lock` records `027081b23c` as an unpinned measurement. An open
pull request is a proposal: it may change before it merges, or it may never
merge. Pull requests are named by number. Bold marks a merged change.

## The pattern: proof support arrives in the expert signature

**A theory can now produce proofs and still be closed to safe mode.** The
bags proof rules (#13224, merged) and the proposed coverings rules (#13137,
draft) are defined under `proofs/eo/cpc/expert/`, not in the main signature.
On `main`, `EoPrinter::isHandled` prints the nine bag rules only when the mode
is unrestricted, and its comment gives the reason: *"bags is an expert theory"*.
Open #13262 states the rule outright: a feature whose proofs rely on *"rules
only in the expert signature"* is refused in safe mode.

So the three layers in `theories.md` (constructed in C++, registered checker,
declared in the signature) need a fourth: **which signature declares the
rule**. A candidate can complete the first three layers in the expert
signature and remain blocked. The step from the expert signature to the main
one is a decision for cvc5, and nothing in the source records what that
decision requires. `ledger.md` keeps the question as `yc-1`.

## Theory axis

| candidate | at the pin | on `main` | in review |
| --- | --- | --- | --- |
| bags | 0 rules, 8 refused skolems, 25 kinds blocked | **9 rules produced and checked, printed only when unrestricted**; `expert/rules/Bags.eo`; 8 refused skolems; 26 kinds blocked; `bags` still cleared (`set_defaults.cpp:140`) | #13233: rules for `table.group`, `table.product`, non-injective `bag.map` and four rewrites; #13131 rewriter; #12964 (draft) fewer skolems |
| finite fields | 11 rules, none produced | still none produced; **#12886 adds `FINITE_FIELD_IDEAL` and `FINITE_FIELD_VARIETY` "for proof production"**, so 8 kinds blocked | #12888, open since 2026-08-25: proof utilities and one new skolem |
| floating point | 0 rules | 0 rules; solver fixes to SymFPU only | #13303: chainable FP kinds in `expert/theories/FloatingPoints.eo`, which affects term declarations and adds no rules |
| higher-order | 2 rules, all layers present, `HO_DEQ_DIFF` refused | same layers: `HO_CONG` has 4 construction sites (3 at the pin); `HO_DEQ_DIFF` refused; `ufHoExp` cleared. **`ufHoExp` now also gates five set operators by kind** (#13035) | nothing found that targets the restriction |

> `python3 -m dokimasia_analyzer.fragment theories <main>` · `python3 -m dokimasia_analyzer.ledger table <main>` · `python3 -m dokimasia_analyzer.signature skolems <main>`

**Bags has moved from having no proof support to being the most active
candidate.** Merged #13224 turns every bag lemma that used to be a
`THEORY_LEMMA` trust step into one of seven rules. Its description lists what
remains trusted as `THEORY_INFERENCE_BAGS`: injective `bag.map`, `table.group`,
`table.product` and `table.join`. #13233 addresses all of these except
`table.join`. After that, three things would still keep bags out of safe mode:
the eight `BAGS_*` skolems the seam refuses, the step from the expert
signature, and the `bags` clear in the shared block.

**Finite fields has begun to wire its vocabulary.** That partly answers the
question `theories.md` asked: why were eleven rules declared and never
produced? The work is unfinished rather than abandoned. Kinds have merged and
utilities are in review. No rule has a construction site yet, so the
`theories.md` row stands. The two new kinds raise the blocked count from 6 to
8 without blocking anything a user could write before.

**Higher-order has grown in reach without gaining proof support.** No
upstream work targets its restriction, and it remains the candidate with the
fewest missing layers. On `main`, though, `illegal_checker.cpp` refuses
`set.map`, `set.filter`, `set.all`, `set.some` and `set.fold` whenever
`ufHoExp` is off (#13035, merged). The reason given is that a rewrite can
eliminate these operators before the theory solver's own logic check sees
them. The new arith kind `STAR_CONTAINS` takes a function-typed argument and
so also needs the higher-order logic. **Promoting higher-order would
therefore affect more than `HO_APPLY`**, and the single blocked uf kind
understates what it holds back. The parent's `fragment` registers the
change: on `main` it lists `ufHoExp` with the options that gate kinds and no
longer as a restriction only on the logic.

**Floating point has not moved.**

**Totals.** On `main`, safe mode blocks **129 kinds**, and the four candidates
account for **83** of them. At the pin the figures were 125 and 80. Three of
the four new blocked kinds belong to candidates: one in bags and two in finite
fields. The fourth is arith's `STAR_CONTAINS`, from the LIA\* work (#12813). The
logic blocks it because it needs the higher-order logic, so it also counts
against the higher-order candidate.

## Option axis

| option | on `main` | in review |
| --- | --- | --- |
| `nlCov` | unchanged, still refused | **#13137 (draft, +2,886)**: proofs for *univariate* coverings, including problems with several variables where each constraint uses only one; rules in `expert/` (`Coverings.eo`, `UPoly.eo`); needs a LibPoly fork release |
| `ufSymmetryBreaker` | still cleared; **#13160 fixes the breaker, #13165 speeds up its invariance check** | #13243 fixes a breaker that answered `unsat` on a satisfiable instance |
| `cegqiBv` | unchanged | #11796 and #11461: proofs for BV invertibility conditions and witness terms; open since 2025-04 and 2024-12, last updated 2026-10-27 |
| `varEntEqElimQuant` | unchanged | nothing found |
| `bvSolver` | unchanged | nothing found |

> `python3 -m dokimasia_analyzer.modes delta <main>`

**`nlCov` is the first Tier 1 option with proof work in review, and that work
is partial by design.** Even after merging, its rules would sit in the expert
signature, as the bags rules do, and they would cover only univariate
problems. For safe mode to accept `nlCov`, cvc5 would also need to restrict
coverings to inputs it can prove, in addition to moving the signature.
Neither step is proposed.

**The symmetry breaker's recent history adds to the argument.** Before
#13243, the breaker could answer `unsat` on a satisfiable instance, which is
an unsoundness that a checked proof would have caught. That supports giving it
proof support, but it also supports leaving it disabled. The case for either
choice belongs in a prioritisation argument; it does not settle the ranking.

**Three options join the safe-only block** (#13249, merged): `bitvectorToBool`,
`boolToBitvector` and `solveBVAsInt`. The safe-mode delta grows from 27 changes
to 30. All three are off by default, and their `no_support = ["proofs"]` entry
already refused them when a user set them. The new rows prevent cvc5 from
enabling them internally: the code comment says `bv-to-bool` can be switched
on by the choice of `bv-sat-solver`. **These rows belong in a fourth group
between Tier 1 and Tier 3:** a user who never asks for them gives up nothing
unless cvc5 would have enabled them internally, and nothing has measured how
often that happens. #13249 says these rows came from implementing
[telos](https://github.com/ajreynol/telos).

**Two neighbouring pull requests are outside this axis.** #13253 moves a BV
static-learning lemma behind a new expert option that is off by default. That
removes the lemma for every user, not only in safe mode, so it is not a
safe-mode cost. #13022 adds proofs for `--macros-quant`, which is the
parent's settled `s-4`.

## Safe mode is getting stricter

**Some recent upstream work adds restrictions instead of removing them.**
Each change corrects a case where safe mode accepted something its proofs
could not cover:

- **#13007 (merged)** refuses `define-fun-rec` and `define-funs-rec` in safe
  mode and `declare-pool` in both restricted modes. The check is in
  `solver_engine.cpp`, at the command level. **Neither axis here covers
  commands**, and the parent's `modes` reads only `set_defaults.cpp`
  (`ledger.md`, `y-2`).
- **#13249 (merged)** adds the three BV preprocessing options described above.
- **#13262 (open)** makes `tuple.project` illegal unless `--datatypes-exp`
  is set, and makes `set.complement` and `set.universe` illegal in restricted
  modes unless `--sets-exp` is set. It also makes the two
  `proof-rewrite-rcons-*-limit` options expert-only and refuses
  ackermannization of uninterpreted sorts under eager bit-blasting.

These are candidates in the reverse direction: features that safe-mode users
have lost or will lose. Each refusal could be reversed by proof support later,
in the way this project ranks the others. `define-fun-rec` is the most visible
to users, but **listing it is not proposing it.** A command axis would need
its own page and the same discipline as the other two axes.

## What this changes, and what it does not

- **The theory ranking needs a column for the signature.** Bags now leads on
  completed layers but sits entirely in the expert signature. Higher-order
  has every layer in the main signature but is held back by an option and a
  skolem, and that option now also blocks five set operators and
  `STAR_CONTAINS`.
- **`nlCov` has gone from no proof support to partial proof support in
  review.** That makes `y-1` (whether the option is load-bearing) more
  pressing, because "univariate only" is useful only if univariate problems
  are where coverings matters.
- **Not reachability, cost or demand.** These are the same limits as on the
  other pages. Activity in a pull request shows that someone is doing the
  work. It does not show that the work is needed.
- **Not the pin.** Re-read this page against whatever the parent pins next,
  and drop rows that have merged or closed.
