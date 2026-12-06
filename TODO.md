# The plan

The goal is **complete proofs, always** (`docs/README.md`).

**This file holds work *we* do**, and it is meant to stay short. Anything we ask
cvc5 to act on is in `docs/README.md`; the reasoning behind any
of it is in `docs/`; the catalogue of checks is
`docs/README.md`. A numbered section in a design note is a
named argument, not a task.

*Numbers below are measured against cvc5 `40a4bb7e4` unless stated.*

## Findings and records

Runs are recorded in `bug_db/`, with a generated [observation view](bug_db/bugs.md).
`prompts/close_bug_db` assesses closure against cvc5's history, as described in
`docs/maintenance.md`; interactions with cvc5 are recorded in
`docs/experience.md`. Review standards are in `dokimasia_analyzer/README.md`.

Migrating the curated issue register into the same identity space as `bug_db/`
remains open work. `i-24` now has an emitted `INFER0001` identity; mapping that observation
to the curated verdict remains a review decision.

## Implementation inventory

The [regression audit cleanup list](regression_audit/todo.md) identifies inactive
tester directives and candidates that need a proof/checker rerun before removal.

The advertised analyzer runs eleven observation-producing analyses (`README.md`).
Fifteen modules exist internally; standalone `gates`, `fragment`, `tcb`, and
`latent` reports are optional developer measurements. Eight modules carry a
`baseline --check` ratchet for CI, with snapshots under `tests/baselines/`.

| module | answers | ratchet |
| --- | --- | --- |
| `tcb` | the proof checker's dependency closure, and what each edge costs | ✅ |
| `ledger` | one row per `ProofRule`: produced, checked, elaborated, printed | ✅ |
| `trust` | every `TrustId` construction site, and the preprocessing correspondence | ✅ |
| `inferid` | whether each `InferenceId` names one program point | ✅ |
| `infer` | whether every inference a theory makes has a proof reconstruction | ✅ |
| `preprocess` | explicit null-generator skolem lemmas on local preprocessing paths | fixtures + pin |
| `proofshape` | literal proof calls versus checker entry arity assertions | fixtures + pin |
| `rewrites` | the 533-rule rewrite vocabulary, RARE vs hand-written vs applied | ✅ |
| `modes` | what safe and stable mode change about the defaults | ✅ |
| `ci` | whether cvc5's proof testing is still attached | ✅ |
| `gates` | which option legalises each term kind, and so each rewrite rule | |
| `fragment` | the supported fragment per theory, and whether it is enforced | |
| `signature` | whether the Eunoia signature agrees with cvc5's account of a rule | |
| `latent` | static inventory − what a corpus reached = **the holes nothing has hit** | |
| `buildmode` | is a safe *build* still an unrestricted build with one option default flipped? | invariant |

## What the analysis is for

Every tool exists to move one number. Not to enumerate — **to measure a gap
between what cvc5 promises and what it enforces, and to watch it close.** A check
producing a list nobody can act on, or a number nobody would notice moving, does
not belong.

Five groups. Each carries metrics and a short list of what is left.

---

## G1 — How many ways can a proof be incomplete?

*The direct measure. Everything else is instrumental to it.*

| metric | today | target |
| --- | --- | --- |
| `ProofRule`s emitted that the Eunoia seam refuses | **14** — 13 behind `--arith-exp`, plus `SAT_REFUTATION` | 0 reachable in safe mode |
| rewrites applied but unprintable | **40** — 38 macro, 2 hard, all blocked in safe mode | 0 reachable in safe mode |
| rewrites the seam takes **only** outside safe mode | **3** — one (`LAMBDA_ELIM`) not otherwise blocked | 0 |
| `TrustId`s constructible | **70 of 75 live** | ranked by safe-mode reachability |
| inferences falling through to a trust step by construction | **79** | ranked by reachability |
| **of that inventory, what any input has reached** | **0 in safe mode, 21 of 203 unrestricted (`docs/maintenance.md`)** | the latent set, named |
| **the latent count** — declared, never reached | **182 of 203** (`latent census`) | shrinking, either way it goes |

**Left to do:** work the 182 down (`t-3`). The count is the headline number and
it should move in either direction — an input promotes a hole to a finding, an
unreachability argument removes it from the inventory.

**What cvc5 can do:** close the holes (`i-7`, `i-18`); declare which seam
refusals are intentional (**R1**, **R6**).

---

## G2 — How much of cvc5 must be right?

| metric | today | target |
| --- | --- | --- |
| the internal checker's compile-time surface | **179 files, 41,446 lines, 8.0% of `src/`** | smaller, and not growing |
| rule checkers over-scoped by a solver include | **6** (`tcb-001` (`docs/experience.md`)) | 0 |

**Left to do:** nothing queued. The kernel obligations
(`docs/README.md`) stay parked behind `i-4` — reconstruction
runs under a search budget with no termination argument, which bounds what any
kernel contract can claim.

**What cvc5 can do:** **R3** — extract the pure `static` helpers out of solver
classes.

---

## G3 — Can we quantify over the entities at all?

*Nameability. Every other analysis is imprecise by exactly the amount this one
is.*

| metric | today | target |
| --- | --- | --- |
| `InferenceId`s produced at exactly one site | **346 of 411 (84%)** | 100% |
| `InferenceId`s produced nowhere | **14** | 0 |
| trust steps built with `TrustId::NONE` | **8** | 0 |
| dead `PREPROCESS_*` ids | **3** | 0 |
| pass↔`TrustId` names not derivable | **7**, incl. `PREPROCESS_BV_GUASS` | 0 |
| theories emitting inferences with no `InferProofCons` | **10** | *unknown by this mechanism* — needs the call site |

**Left to do:** general proof-generator resolution beyond `INFER0001`'s
explicit-null preprocessing subset, and the rest of G3's precision, need the
AST tier — deferred until **R1** has been asked for.

**What cvc5 can do:** **R4** (one id, one site), **R7** (derivable names),
**R10** (rule on the hygiene standard (`docs/README.md`)). **R7b** is
withdrawn (`docs/README.md`) — it would have published cvc5's internal
RARE file layout in a public API header to save us a directory scan.

---

## G4 — Does safe mode do what it says?

*The contract, and the one place cvc5 has already made a promise we can hold it
to.*

| metric | today | target |
| --- | --- | --- |
| options declaring no proof support that safe mode leaves on | **1** (`stringLazyPreproc`; `macrosQuantMode` is spurious (`docs/README.md`)) | 0 |
| completeness chain links that hold | **4 of 5** — and the fifth cannot be stated (`docs/README.md`) in safe mode at all | 5, asserted |
| build-matrix jobs running a proof tester | **4 of 22** | — |
| term kinds carrying an option gate | **59** | — |
| the supported fragment | **341 kinds over 14 theories**; 216 available, 125 blocked | stated somewhere |
| expert options gating no term kind | **2** (`ufHoExp`, `fpExp`) — the axis a kind list cannot express | — |
| **holes reached in safe mode over `regress0`** | **0, over 1,061 proofs (`docs/maintenance.md`)** | stays 0 |

**Left to do:** `t-1` (an input for `i-1`) and `t-5` (per-logic breakdown).

**What cvc5 can do:** **R2** (assert the completeness implication — the next
thing we would report (`docs/README.md`)), **R5** (`no_support` covers
defaults), **R8** (safe mode prunes at build time).

---

## G5 — Is completeness a property of the code, or of a budget?

| metric | today | target |
| --- | --- | --- |
| RARE rules vs hand-written | **439 / 94** of 533 | — |
| theories enabled in safe mode with no RARE rules | **2** — `datatypes`, `quantifiers` | — |
| the RARE↔C++ correspondence | established **only by runtime search** (`i-17`) | tested |

**Left to do:** nothing we can build. `i-4` is the standing limit: reconstruction
runs under `--proof-rewrite-rcons-rec-limit` with no termination guarantee, and
nothing short of a termination argument settles it.

**What cvc5 can do:** **R9** — test each RARE rule against the rewriter.

---

## The queue

Everything above that is not on this list is context, not a queue.

**Reordered 2026-12-06.** A certifying port of cvc5 ([telos](https://github.com/ajreynol/telos))
finds proof holes faster than reading the source does. `docs/README.md`, *Beside a
certifying port*, argues what that leaves to us. `t-8` to `t-10` come first. `t-1`
and `t-3` hunt holes by reading, and in a theory the port covers they wait for a
runtime result.

| | | why |
| --- | --- | --- |
| **t-8** | **Carry the 40 trusted probes.** | `rewriter_report/runs/a3f47bdffd.json` has 40 probes whose proofs contain trust steps: inputs we already hold that reach holes, which the report turned into grades. Re-run each on current cvc5 with `--safe-mode=safe --check-proofs-complete`. Record each one that still fails as a kind A finding in `bug_db/`, after checking telos's `test/rewriter/cvc5-holes/` and `cvc5-trust/` so that nothing goes to cvc5 twice. Then give the other `low`, `suspect` and `none` rows reproducers in the same form |
| **t-9** | **Settle `IDOF_LEN` and `CTN_STRIP_ENDPT`.** | Our report graded both `medium` (covered, ethos-checked) at the pin; telos records both as rewrites cvc5 has no proof of at `bab27e4f17`. One account is wrong, or the revisions differ. Either outcome corrects a grade, and a wrong `medium` says how far the other grades can be trusted |
| **t-10** | **Offer telos a worklist, and ask first.** | Per cvc5 commit: every rewrite, `TrustId`, `InferenceId` and `ProofRule`, with our grade and what changed since telos's reference commit. The ratchets compute most of it already. Build it only if telos says it would use it; telos keeps no discussion file, so a person carries the question |
| **t-1** | **Get an input for `i-1` (`LAMBDA_ELIM`).** | The only candidate that could become a rank-1 finding, and static work cannot settle it. **One attempt has failed** — a plain `define-fun` runs clean in safe mode; the macro is expanded before the rewriter. Needs a benchmark that keeps a lambda alive. Treat `s-6` (`docs/README.md`) as the cautionary case |
| **t-2** | **Re-run the corpus census on a clean upstream build.** | The census (`docs/maintenance.md`) was produced by a binary built from `ajreynol/CVC4` with local modifications, so it is the one set of numbers a reader cannot re-check by fetching the pin. Listed as a debt in `scripts/cvc5.lock`, and it needs a build we do not have |
| **t-3** | **Work the latent set down.** | `dokimasia_analyzer.latent` now names **182 holes no input has reached**. Each needs an input (it becomes a finding) or an unreachability argument (it leaves the inventory). Start with the 5 latent seam rules — `SAT_REFUTATION` is the one that is not arith |
| **t-4** | **Answer cvc5 [#12899](https://github.com/cvc5/cvc5/pull/12899) with `BUILD0001`.** | The build-mode check passes; its command is documented in `docs/maintenance.md`. We are **not** asking for the configure restriction to be lifted — it is a deliberate simplification. We are reporting what it costs (only safe-build diagnostics on a debug binary) and offering the invariant that keeps the cost that low, as a kind B (`dokimasia_analyzer/README.md`) adoption; better still if cvc5 owns it and ours retires |
| **t-5** | **Carry `i-3`/`R2` and `i-2` to cvc5.** | The two rows that clear the bar (`dokimasia_analyzer/README.md`). `i-3`: the completeness flag cannot be set in the mode that promises it. `i-2`: safe mode refuses `--strings-lazy-pp` *because it lacks proof support*, then runs with it on. Both are one command to check and a one-line call to fix — see the verdicts (`docs/README.md`) |
| **t-6** | **Run the two `set.choose` inputs for `i-24`.** | Both are in the row (`docs/README.md`); each is six lines and `unsat`, and the whole task is `--safe-mode=safe --produce-proofs --check-proofs` on a binary. Where `t-1`'s problem is *finding* an input, this one's is *running* one — so it is the candidate closest to becoming the first rank-1 finding. The static chain holds at every link; the step nothing has tested is whether the lemma survives preprocessing into the final proof. Treat `s-6` (`docs/README.md`) as the cautionary case |

Deferred until **R1** has been asked for, because R1 would retire most of what
they are for: the AST tier (`API0001`–`0004`, general generator resolution beyond the
explicit-null subset of `INFER0001`), `SEAM0002` (the
unhandled *argument* set of the conditional arms), `ELAB0002`/`0003`
(granularity is a runtime property).

## Standing

- **A design question is answered with a check.** When a cvc5 developer asks
  *why is this the way it is*, the deliverable is an invariant, a verifier, and
  a test showing the verifier fire — not an opinion and not a reading. The
  standing decision and the register are `docs/experience.md`.
- **One command.** `python3 -m dokimasia_analyzer check <cvc5>` runs every ratchet in a
  single process, reading `src/` once instead of once per tool: **2.4s, down
  from 7.4s**. `report` prints the advertised analyses by default;
  `--analysis` selects reports explicitly, and `write` re-records baselines.
- **Ratchets, in CI.** Eight tools carry `baseline --check`. `.github/workflows/checks.yml`
  runs the whole suite and every ratchet on each push, against the commit
  [`scripts/cvc5.lock`](scripts/cvc5.lock) pins. Re-run the corpus census per cvc5
  release, not per change.
- **The pin must be upstream.** Every published number names a commit on
  `cvc5/cvc5 main`, so anyone can fetch it and re-check us. `tests/test_pin.py`
  fails if a document quotes a commit the lock does not account for — every
  document under `docs/`, the filed findings included, and the one claim the
  analyzer prints rather than commits. Numbers that genuinely cannot be taken at
  the pin — a runtime measurement needs a build — are listed as debts in the
  lock, with a reason.
- **Assert against something that cannot move underneath the assertion.** That
  is what the pin buys, and it is why the ratchets never measure a moving
  upstream: a ratchet against a branch tip measures two things at once and
  cannot say which moved. The first thing ours caught was exactly that — a
  baseline naming an `InferenceId` cvc5 has never had, which a re-measuring job
  would have reported as a change in cvc5.
- **A check that can silently skip is worse than no check.** Tests needing a
  cvc5 checkout skip without one, so CI runs the suite twice — once with no
  checkout and once with the pinned one — and the skip is never the state CI
  reports. Where a check can only be meaningful at the pin, it says it is
  skipped and names the revision it found instead of passing quietly.
- **Hosting the code is a service; hosting the verdict is not.** A check of our
  work that runs only in somebody else's CI cannot go red in the change that
  causes the drift. Where another repository offers one, we fetch and call it
  from our own CI — the way we already fetch the policy checker and
  `koine_append_db` — and keep the failure here.
- **A finding is confirmed before it is filed**, and for a defect that means an
  input. See **The bar** in `dokimasia_analyzer/README.md`.
- **A false positive is our bug**, including a retracted number and a fabricated
  baseline entry. Settled claims are in `docs/README.md`; corrections prompted
  by cvc5 are recorded in `docs/experience.md`.
- **We never open a pull request or an issue.**
  See **The bar** in `dokimasia_analyzer/README.md`.
- **Prefer the claim a maintainer can refute in one command.** Of the recent
  things we got wrong, every one was a static argument that read correctly and
  was false, and every one was caught by running something.

## Deliberately not doing

- **General cvc5 development.** That work belongs to
  [Paideia](https://github.com/ajreynol/paideia), which is authoritative for it.
- **Performance work**, including proof-production overhead. That belongs to
  [Tachyon's Elaphros](https://github.com/ajreynol/tachyon/tree/main/tools/elaphros).
- **Fuzzing.** murxla's job (`docs/maintenance.md`). What we can
  contribute is a fragment description — *a hole here needs a formula with these
  features* — not a fuzzer.
- **Alethe.** Not on the critical path and not available in safe mode, so it
  cannot bear on the contract.
- **A diagnostic/SARIF framework and a generated check registry.** Modelled on
  anoieu and never needed: `docs/README.md` is written by hand and is accurate,
  and the check-code namespace is not currently carrying weight — most tools
  answer their question without printing a code. Revisit if we ever ask cvc5 to
  run our checks in their CI (**R11**), which is when a machine format matters.
  **This is not the same as machine-readable output, which exists**: the
  analyzer dump is a JSON list of observation records whose ids carry no
  revision, and a second consumer reads it. A tool wanting our findings as data
  wants `--no-update --dump`, not a framework.
- **A `holes/` regression corpus**, until there is a hole to put in it. Safe mode
  reaches none.
- **An AST tier**, until the table tier is exhausted and **R1** has been asked
  for.
- **Network access on any analysis path.** An analysis whose result depends on
  when it ran is not a measurement, and a check that can fail on a slow network
  is a check people switch off.
