# Candidate feedback

**Nothing here has been carried anywhere, and nothing here travels by machine.**
This is the shelf for anything this project would want to say to cvc5, or ask of
dokimasia, accumulated in one place so that a person can weigh it in one sitting
rather than finding it scattered through an argument.

**A row is a candidate, not a request.** Putting something here costs nobody
anything and obliges nobody. A row leaves this file only when a person takes it
to the parent's ordinary reporting discipline, and this project has no lighter
standard and no separate channel.

## To cvc5

| id | what we would say | what would make it worth saying |
| --- | --- | --- |
| `yc-1` | **What moves a theory's rules from the expert signature to the main one?** Bags is proof-producing on `main` (#13224), and coverings proofs are in review (#13137), but both put their rules under `proofs/eo/cpc/expert/`. `EoPrinter` prints the bag rules only in unrestricted mode, and #13262 treats expert-only rules as grounds for refusing a feature in safe mode. A theory can therefore complete the C++, checker and signature layers and still be closed to safe mode, and no document says what promotion requires | Ask once #13233 merges and the only trusted bags inferences left are `table.join` and the eight refused skolems. At that point the question concerns a specific theory |

## To dokimasia

Measurements this project wanted and the parent does not have. **Asking is not
proposing**: whether any of these becomes a check is the parent's decision, and
the parent's plan already declines to add instruments that answer nothing.

| id | what we wanted | why the argument needed it |
| --- | --- | --- |
| `y-1` | **Which of the five safe-only options is load-bearing**, on inputs safe mode already accepts. Not how much slower — just whether dropping the technique changes an answer or a timeout on anything in a corpus | The option axis can say what each refusal *is* and nothing about what it *costs*. Without this the ranking is by annotation rather than by effect, and `nlCov` ranks first only because it is the one safe mode refuses loudest. **Expect this to be declined or deferred**: it needs a build and a corpus run, which is the parent's own `t-2` debt, and the parent's plan declines instruments that answer nothing |
| `y-2` | **Command-level refusals.** `modes` reads `set_defaults.cpp`, and `fragment` reads `illegal_checker.cpp`. On cvc5 `main`, `solver_engine.cpp` refuses `define-fun-rec` and `define-funs-rec` in safe mode and `declare-pool` in both restricted modes (#13007). No parent instrument lists refusals made at the command level, so neither axis here can count them | `upstream.md` found these by reading a commit log. A third axis, covering what safe mode stops you from *declaring*, cannot be compared like the other two without a list. **Low priority**: there are only three commands so far, and a person can read them |
