# Removing regression tester disables

## Review of cvc5 main on 2026-12-17

At cvc5 `567bc5ec3e3896615ad9309011fcab11793f2f2c`, **seven directives
are candidates for removal**. Two are inactive and five passed the checks
they would restore locally. **Keep all 46 CPC reference opt-outs** until
Ethos can check the affected inputs. Paths below start at `test/regress/cli/`.

The source scan found 115 direct exclusions in 114 of 4,892 files. One file
disables both proof and CPC. The runner removes Kairos when either is
disabled. Only explicit opt-outs count in the reference row.

| Tester or facet | Direct | Inherited only | Affected files |
| --- | ---: | ---: | ---: |
| proof | 47 | 0 | 47 |
| cpc | 22 | 46 | 68 |
| cpc-kairos | 0 | 68 | 68 |
| cpc-reference | 46 | 0 | 46 |

With the exclusions intact, the safe build passed **2,836** registered
`regress0`–`regress2` cases, skipped **1,881** and failed **0**. The full
CTest log records 1,325 Ethos invocations, 1,268 with a reference. The 57
ordinary checks include 47 explicit opt-out variants and 10 automatic
fallbacks. The source scan also covers higher levels and unregistered files.

### Remove inactive CPC directives separately

| Regression | Why removing just the CPC directive leaves coverage unchanged |
| --- | --- |
| `regress0/cores/unsat-assumptions-only-no-core.smt2:6` | The proof disable already removes CPC and Kairos. The expected output also includes a core error. Keep the proof disable to preserve that error. |
| `regress0/proofs/annotate-theory-lemmas-pp-merge.smt2:5` | The scrubber expects `3`. The CPC testers require exactly `unsat`. |

### Restore five checks in a second change

| Regression | Directive to remove | Evidence with the directive removed |
| --- | --- | --- |
| `regress0/prop/cadical_bug2.smt2:4` and `cadical_bug5.smt2:4` in the same directory | proof | Internal proof checks passed in unrestricted, safe and safe with assertions. The mixed answers make the external testers inapplicable. |
| `regress0/prop/cadical_bug4.smt2:4` | proof | The same three builds passed proof and CPC. Both safe builds passed Kairos. Unrestricted also passed Alethe. The incremental command line selects ordinary Ethos checking. |
| `regress0/parser/sort-term-overload-simple-unsat.smt2:6` | cpc | Unrestricted proof passed and Ethos returned `correct` with `--term-sort-overload`. |
| `regress1/quantifiers/cdt-0208-to.smt2:6` | cpc | Unrestricted proof passed and Ethos returned `correct` with `--full-saturate-quant`. |

The last two require unrestricted mode, so Kairos cannot run there. Applying
both changes to a disposable copy left exactly 44 proof, 18 CPC, 0 Kairos
and 46 reference directives. All applicable checks above passed again.
The full upstream build matrix remains to be checked.

### Fix proof failures first

- **Cyclic proof** in `regress0/proofs/proj-issue725-nnf-norm-rcons.smt2`.
  Unrestricted cvc5 prints `unsat` and aborts in
  `src/proof/proof_node_updater.cpp:193` before invoking Ethos. Reproduce
  with `cvc5 --dump-proofs --proof-print-conclusion` and that file.
- **Incomplete string proof** in `regress0/strings/alpha-card-1-unsat.smt2`.
  Both safe builds abort on `THEORY_INFERENCE_STRINGS` with
  `--strings-alpha-card=1 --check-proofs --proof-check=lazy`. The unrestricted
  CPC runner accepts Ethos's `incomplete` verdict here and on
  `regress0/fp/word-blast.smt2`. Keep both disables.
- **CPC rule checks** failed on `instantiate` in `proj-issue509-fp-set-comprehension.smt2`,
  `dt_inst` in `dd_SA10-027-dt-ipc.smt2`, `quant-unused-vars` in
  `issue11066-fresh-binders-err.smt2` and `lambda-elim` in
  `ho-choice-partial-mbqi-enum.smt2`. Ethos also reported missing
  `rel.table_join`, `rel.project`, `real_algebraic_number` and `MATCH_BIND_CASE`
  symbols. Disabling reference checks alone fixed none of the eight direct
  CPC failures exercised in the safe build.

### Fix reference checking in Ethos

The 46 files have 47 command lines because `legacy-datatype-tester.smt2` has
two. All 47 passed base, internal proof and ordinary CPC checks in safe mode.
After removing just the facet directive, **all 47 failed**. The proof files
sent to Ethos contained the reference in every retry.

| Input feature from the source comments | Files | Observed failure | Example |
| --- | ---: | --- | --- |
| Unary `and` or `or` | 23 | Assumption absent from referenced assertions | `regress0/proofs/dd_pf_739.smt2` |
| Mixed integers and reals | 17 | Type checking failed | `regress0/quantifiers/floor.smt2` |
| Reused `:named` identifiers | 3 | Unknown symbol | `regress0/named-expr-use.smt2` |
| Legacy datatype testers | 1 | Unknown `is-C` in both variants | `regress0/parser/legacy-datatype-tester.smt2` |
| Relation sort | 1 | Unknown `Relation` | `regress0/rels/rel_conflict_0.cvc.smt2` |
| Variable sharing a sort name | 1 | Unexpected type | `regress0/quantifiers/dd.sparknacl-stream-bv-var-elim.smt2` |

Start with unary connectives and arithmetic coercions. They account for 40
of the 46 files. Rerun `--tester cpc-reference --verbose` in the **audit**
to list every input and its source explanation.

### Other follow-up

- Check the time budget before restoring `regress1/bv/divtest.smt2`,
  `regress1/quantifiers/bug802.smt2` and `regress2/instance_1444.smtv1.smt2`.
  Each passed safe proof, CPC and Kairos locally. The latter two took about
  27 and 31 seconds respectively for the Kairos tester. The separate
  `regress2/quantifiers/issue10805-syqi-no-arr-const.smt2` also passed locally
  but is disabled by CMake for timeout, as is the higher-order case above
  for an assertion failure.
- Document the remaining unexplained directives. In `regress0/`,
  `proj-issue712-difficulty-elim-subtypes.smt2` passed internal proof but
  the difficulty output spoiled CPC extraction. Consider narrowing the
  disable to external checks. `proofs/issue13068-proof-log-lemma-order.smt2`
  combines incompatible `--proof-log` and `--dump-proofs` options.
  `bv/abstract/unsat-nary-mul-odd.smt2` shares the other abstraction tests'
  solver switch in `src/smt/set_defaults.cpp:1169`. A proof run can pass
  without exercising the intended abstraction.
- Add `REQUIRES: unrestricted-mode` to `regress3/arith_prp-13-24.smt2` and
  `regress4/bv/abstract/abv-klee-select-index.smt2` if they should run under
  the same selection rules. Their unmodified base tests fail in safe builds
  on expert options. Safe CI excludes these levels. The CMake-disabled
  `ho-choice-partial-mbqi-enum.smt2` likewise needs a mode guard before reuse.

### Replay scope

The audit itself only reads source. Separate Linux x86-64 runs used local
safe and unrestricted builds of the revision above, plus a safe build with
assertions for the leading candidates. They used that tree's CPC signature,
Ethos `74756fb0c4a8be42e0867c4fb718c012172d5507`, Kairos
`64dec90226f0aa409424933549a89fdb121754c6` with its Logos pin checked, and
a local Carcara 1.1.0 for Alethe. CTest ran `base`, `proof` and `cpc` with
`TEST_TIMEOUT=90`. The individual retries used `run_regression.py` with
`--use-skip-return-code` on copies with one directive removed. All benchmark
options, expectations, scrubbers and requirements were preserved.

Of 22 unrestricted CPC retries, 17 failed, two passed and three skipped
(two inactive and `bug812_approx.smt2` requiring GLPK). Of 47 unrestricted
proof retries, 25 failed, 18 passed and four reached the local 30-second
process limit. The timeouts were `abv-mul-select-operand.smt2`, `issue9874.smt2`,
`issue7056.smt2` and `abv-klee-select-index.smt2`. Extra checker and assertion
runs used 60 seconds. These local limits do not establish CI timeouts.

<details>
<summary>Historical review of the pinned checkout and October upstream response</summary>

**Upstream update, reviewed 2026-10-06:** cvc5
[#12973](https://github.com/cvc5/cvc5/pull/12973) removed the four inactive
proof directives below and documented many retained exclusions. It also removed
the CPC disable from `stream-x2014-09-18-unsat.smt2`. These changes remain at
upstream main `553db22e0ed4b9d2a52cf1fa6169415c99e3374b`; this source review did
not rerun the tests. [E16](../docs/experience.md#e16-cvc5-explained-proof-test-exclusions-and-removed-stale-disables)
records the response. Counts and source lines below describe the original
pinned snapshot, not current main.

Source review on 2026-09-21, against cvc5 `40a4bb7e43` (the reference in
`scripts/cvc5.lock`). Scope: the **49 proof and 19 CPC directives** reported by
the audit. Suite-wide exclusions are out of scope. CPC-Logos is not registered
at this revision, so there are no CPC-Logos directives to assess.

Four proof directives are redundant under the current harness. Other candidates
below require execution before removal. No solver/checker runs were performed,
and no cvc5 regression file was changed. Regression paths below are relative
to cvc5's `test/regress/cli/`; other source paths are relative to cvc5's root.

## Remove four inactive proof directives

- [x] Inspect all 68 directives against the runner's expected-output metadata
  and proof/CPC applicability conditions.
- [x] Remove the following four `DISABLE-TESTER: proof` lines in a cvc5 patch.
  Landed in #12973; their expected outputs still contain no `unsat` at the
  reviewed revision.

| Regression and directive line | Expected output | Assessment |
| --- | --- | --- |
| `regress0/nl/issue12499-learned-rewrite-mod-range.smt2:4` | `sat` | proof tester does not apply |
| `regress0/prop/issue11867.smt2:2` | `sat`, `sat` | proof tester does not apply |
| `regress0/prop/red-psyco-134.smt2:2` | `sat` | proof tester does not apply |
| `regress1/sygus/issue4025-no-rlv-cond.smt2:2` | `sat` from `set-info :status` | proof tester does not apply |

Evidence: `run_regression.py:188` requires an `unsat` token for the proof
tester. The inherited LFSC, Alethe and CPC testers each require exactly
`unsat` (`:208`, `:276`, `:352`). Expected-output extraction and its fallback
to `set-info :status` are at `:914` and `:945`. None of these four files has
an expected `unsat`, so removing the proof directive changes no tester's
applicability. Existing unsat-core or other tester directives can stay.

This is metadata cleanup, with **no added proof coverage**. It would reduce
the proof `yes` count from 49 to 45 at this revision. The remaining 45 proof
directives and all 19 CPC directives pass their respective applicability
checks; there is no equivalent inactive-CPC cleanup in this snapshot.

## Retry performance exclusions first

- [ ] Retry these two proof directives independently, keeping unrelated tester
  directives in place. Remove only after successful runs within the affected
  CI configurations' time budgets.

| Regression | Recorded explanation | What to establish |
| --- | --- | --- |
| `regress1/bv/divtest.smt2:2` | `slow conversion` | Whether internal proof checking still needs a disable; then test CPC, which inherits this proof disable. Slowness alone does not establish a timeout. |
| `regress2/fp/issue7056.smt2:2` | `timeout with unsat cores` | Whether proof and CPC testing time out when the separate unsat-core tester remains disabled. The comment alone does not answer this. |

These are the explicit performance explanations among the direct proof/CPC
disables: one timeout and one slow-conversion comment. Missing explanations
must not be relabelled as timeouts without a run or historical evidence.

## Establish why unexplained directives remain

- [ ] Retry the following cases, recording a specific failure or a successful
  result for each. These are investigation candidates, not established fixes.

| Regression | Tester | Why retry it |
| --- | --- | --- |
| `regress1/quantifiers/bug802.smt2` | proof | #12973 now records a nightly timeout from #11927. Retry only within the affected time budget. |
| `regress2/instance_1444.smtv1.smt2` | proof | #12973 now records a known proof bug from #6151 and requires revalidating inherited external checks. |
| `regress1/quantifiers/cdt-0208-to.smt2` | cpc | #12973 now records incomplete Ethos support for codatatypes, citing #11405 and #11541. Revisit after addressing that obstacle. |

The fourth original candidate, `regress1/quantifiers/stream-x2014-09-18-unsat.smt2`,
no longer disables CPC after #12973.

- [ ] For the other unexplained directives, recover the introducing change
  before proposing removal. Preserve the intended option coverage: making a
  proof run pass by deleting the option that the benchmark tests is not a
  successful restoration of that test.

## Keep exclusions with an identified obstacle

- [ ] Revisit these after addressing their obstacle, rather than removing the
  directive as a standalone cleanup.

| Regressions | Evidence and required work |
| --- | --- |
| `regress0/deep-restart/dd.fuzz21.smtv1.smt2`, `regress0/deep-restart/dd.wrong-sat-020322.smt2` | Deep restarts are explicitly incompatible with proofs in `src/smt/set_defaults.cpp:1148`. |
| `regress0/quantifiers/issue11066-fresh-binders.smt2` | Fresh binders are explicitly incompatible with proofs at `src/smt/set_defaults.cpp:1101`. |
| `regress0/quantifiers/lra-triv-gn.smt2` | Global negation is explicitly incompatible with proofs at `src/smt/set_defaults.cpp:1107`; its `unsat` answer is not a refutation of the original assertions. |
| `regress0/quantifiers/dd.german169-lemma-inp.smt2` | Lemma inprocessing is explicitly incompatible with proofs at `src/smt/set_defaults.cpp:1159`; all three command-line variants must retain their intended coverage. |
| `regress1/quantifiers/dump-inst.smt2`, `regress1/quantifiers/dump-inst-i.smt2` | Their comments explain that proof production changes the instantiation output. Isolate proof coverage in a companion test or revise the output contract first. |
| `regress0/uf/distinct-elim-threshold-unsat.smt2` | Its comment explains that benchmark output interferes with the external proof stream. Isolate the outputs before enabling CPC. |
| `regress0/quantifiers/dd_SA10-027-dt-ipc.smt2`, `regress0/quantifiers/nl-sqrt2-q.smt2` | Recorded CPC obstacles are overloaded constructors and real algebraic numbers respectively. No fix was established by this review; require successful CPC replay before removal. |

## Evidence required for the remaining removals

- [ ] Use a disposable cvc5 checkout and remove only the candidate directive.
  Invoking a tester while leaving its disable in place can produce a misleading
  successful run that never exercises the tester.
- [ ] Run the regression harness for base, proof and CPC as applicable, retaining
  every `COMMAND-LINE` variant, expectations, scrubbers and feature requirements.
  When removing a proof directive, also check the external testers it re-enables
  wherever they are selected by CI.
- [ ] Record cvc5 and checker revisions, build configuration, arguments, elapsed
  time and the actual executed tester results. A skip or an applicability failure
  does not demonstrate newly working proof coverage. For timeout cases, preserve
  the relevant CI budget and do not accept a timeout converted to a skip.
- [ ] Regenerate the audit and verify that only the intended `yes` entries were
  removed. Keep metadata-only cleanup separate from demonstrated coverage gains.

</details>
