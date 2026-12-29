# Contributing to Lyren

Start with one observable behavior. The [language specification](../lyren/.x/spec/)
describes the target. The bootstrap, dependent checker and next-dialect
checker support different fragments. A rule can have a passing reference
test and still be missing from the compiler.

Check [roles and review](CONTRIBUTING.md#roles-and-review) before choosing
scope and [how to land changes](CONTRIBUTING.md#commit-and-merge-policy)
before publishing. Leave [reproducible decisions](CONTRIBUTING.md#keep-decisions-reproducible)
in the checkout so the next person can continue without chat history.

For coverage work, follow the [conformance loop](../.agents/skills/lyren-conformance/SKILL.md).
For the [progress dashboard](../.x/progress/README.md), run `./x progress` to
refresh the JSON. Add `--github` for linked issue titles and states. Use
`./x tui` in a terminal or `./x dashboard` for offline HTML. To follow
[`origin/main`](../.x/progress/README.md#follow-main) in a browser, run
`./x dashboard --watch`. The counts are recorded claims. Check the replay
for what actually ran.

## Choose a workflow

The [project guide](../AGENTS.md#select-the-work) links the same workflows
for humans and agents. Select one by task, then use the current handoff
below for the next unblocked change. For example, start a literal fix with
`$lyren-frontend` and verify the corpus separately with `$lyren-corpus`.
The instructions live in the repository under `.agents/skills/`.

## First session

1. Read the [setup and trust notes](../.x/setup.md).
   With Nix, use [the root flake](../.x/setup.md#with-nix) to install `lyr` or
   `./x dev` to enter the development shell.
   In a trusted checkout run `./x boot`, then `./x std_tests`. Use
   `./x check` for the workspace group. It does not run every corpus adapter.
2. Pick a row below. Check the open pull requests, the
   [open issues](https://github.com/ubugeeei-prod/lyren/issues) and recent
   changes before editing a shared file. Open a draft early, so that others
   see which behavior and paths you are taking. Work on a separate row if
   someone already owns the next step.
3. Reproduce the gap before changing expectations. Keep a positive and a
   negative control. Follow the [review guide](CONTRIBUTING.md) and
   [evidence policy](ENGINEERING.md#keep-the-expected-result-independent).
4. Update the affected row in the same change. Record the command, actual
   observation, remaining gap and next unblocked step. Link the issue or
   commit for active work. Keep personal assignments in the coordination
   thread so this page stays useful after a handoff.

## Current handoff

On 28 December the owner adopted the [mathematical foundations direction](../lyren/.x/spec/48-mathematical-foundations.md):
keep predicative Cubical Type Theory, use scoped resizing and explicit axiom
admissions, automate subtype proofs and support checked nested induction.
Homotopy levels, paths over propositions and subset extensionality are a
[library](../lyren/std/proof/README.md#propositions) now, without a new rule.
The checker can [wait for an argument](../lyren/compiler/dependent/implicits.md#inputs-that-wait)
to determine a level and [derive `is_prop`](../lyren/compiler/dependent/implicits.md#hypotheses)
for functions and pairs. The [library test](../tests/dependent/library/fibers.lyr)
compares both derived paths with the explicit laws for a family of propositions.
The checker also uses [registered evidence](../lyren/compiler/dependent/modules.md#registered-evidence)
and reports the claim that needs a unique witness. For a family application,
[registration](../lyren/compiler/dependent/modules.md#who-may-register-a-proof)
belongs to the family or type owner. Other modules can pass a proof explicitly.
E36 distinguishes missing, ambiguous and cyclic evidence. The [audit](../lyren/compiler/dependent/modules.md#assumption-audits)
checks the unit under both [package policies](../lyren/compiler/dependent/modules.md#package-policies)
with `--allow-axioms package`. [`--verify-ledger`](../lyren/compiler/dependent/modules.md#verify-a-saved-ledger)
replays the audit. Each audit [checks both sets against direct uses and seals in checked terms](../lyren/compiler/dependent/trusted.md#cross-checking-dependencies).
[Boolean induction](../lyren/compiler/dependent/sums.md#booleans) supports decidable equality.
The [first Lyren model](../lyren/compiler/dependent/judgments.md) checks dependent functions and booleans.
See [#4838](https://github.com/ubugeeei-prod/lyren/issues/4838) for the remaining work.

Observed on 25 December 2026 at `0a8ec7748`. Main moves every few minutes, so
repeat an observation before you build on it. Each guide lists its gaps, usually under
*Not yet*. The last column names steps that no pull request covered at that time. Look
for new ones first, for example with `gh pr list --search "feat(generate)"`.

| Area | Runs on main | Free next step |
| --- | --- | --- |
| [Next-dialect checker](../lyren/elaborate/) | Type parameters, sums, records, products, options, results, clauses by pattern under a signature or with one input determined by [constructors](../lyren/.x/tests/types/clauses/values.lyr), [arrays](../lyren/elaborate/arrays.md), [slices](../lyren/elaborate/slices.md), [vecs](../lyren/elaborate/vecs.md), cells, futures, effect rows, guards, pipelines and closed [modules](../lyren/elaborate/modules.md), with moves, loans and regions. A [polymorphic callback](../lyren/elaborate/declarations.md#polymorphic-inputs) can take `option a` with a loan for `a`. Calls [leave out dictionaries](../lyren/elaborate/dictionaries.md) of one type, and those for each `option a` are missing. The checker is one unit for the [wide compiler](../lyren/bootstrap/c0/core/README.md#units-with-more-tokens), which reads 1,835,007 bytes and 327,678 tokens and emits 455,000 [instructions](../lyren/bootstrap/b0/README.md#length). It has nearly all of the 4,080 functions that [the lifter](../coda/lift/README.md) of Coda takes | The type of an input that only its calls tell, unsupported `binder` today, with the pending cases of [INF.RANK](../lyren/.x/tests/inference/rank/conflicts.lyr). A loan for a bare input `a` of a polymorphic callback, still [unsupported `region`](../tests/compiler/judgments/cases/rank_lent.lyr). After `./x boot --jobs 1`, the [clause replay](../lyren/.x/tests/reproduce.md) gives `true` in both runs of TYP.CLAUSE.070. It accepts [TYP.CLAUSE.033](../lyren/.x/tests/types/clauses/types.lyr) and gives `(7, 0)` in both runs of [TYP.CLAUSE.131](../lyren/.x/tests/types/clauses/overloads.lyr). Next are clauses by pattern without a signature that [take several inputs](../tests/next/untyped/columns.lyr), belong to [a local](../tests/next/untyped/inner.lyr) or stand as an argument. Recursion without a written signature, unsupported `recursion` today. The checker tracks [initially empty records](../lyren/elaborate/updates.md#places-without-a-first-value) up to eight fields, including [joins and drop order](../lyren/.x/tests/ownership/places/empty_fields.lyr) and [cancellation](../lyren/.x/tests/ownership/places/empty_cancel.lyr). Larger records need a whole first value. A ninth field would need more than three bits for its index in the [evaluator](../lyren/interpret/empty_places.lyr) and [generated code](../lyren/generate/runtime_vecs.lyr). A loan of [an owner without a name](../lyren/elaborate/loans.md#owners-without-a-name) in a closure, a task, a cell or a failure, unsupported `region` or `conflict` today. A copy of a function that [captures nothing](../lyren/.x/tests/ownership/pointers/reads.lyr) where a type parameter or `ptr.read` asks for one, unsupported `generic` until a type tells what its function captured (MEM.ADDR.025 and 026). `mapping t` for [registers](../lyren/elaborate/pointers.md#scalar-accesses). [Lemmas](../lyren/elaborate/propositions.md#lemmas) and [decisions](../lyren/elaborate/propositions.md#decisions) prove what a call asks for. The pending cases of [proofs.lyr](../lyren/.x/tests/evaluation/programs/proofs.lyr) each name what they need, and a type of its own with an index is the first step of RUN.PROG.148 |
| [Evaluator](../lyren/interpret/) | What the checker accepts, apart from its [gaps](../lyren/interpret/README.md#not-yet). [RUN.UNIT.315–317](../lyren/.x/tests/evaluation/units/passed_places.lyr) exercise patterns on scalar loans in options. Request `D` gives `(8, 0)` and `true`. [EFF.FAIL.349–352](../lyren/.x/tests/effects/failure/selected.lyr) distinguish widths through aliases of `option`. [MEM.OWN.358–366](../lyren/.x/tests/ownership/owners/temporary_calls.lyr) check cleanup after immediate calls. [RUN.PROG.142–144, 314, 375–381](../lyren/.x/tests/evaluation/programs/endings.lyr) and [398–403](../lyren/.x/tests/evaluation/programs/duties.lyr) cover local destructors, linear patterns, moves, effects and failure. [RUN.PROG.382–397](../lyren/.x/tests/evaluation/programs/owned_inputs.lyr) cover ownership transfer and typed failures before and after the move. [RUN.PROG.404–415](../lyren/.x/tests/evaluation/programs/owned_paths.lyr) and [416–423](../lyren/.x/tests/evaluation/programs/required_paths.lyr) check linear payloads, returned owners, branches and [partial moves before cleanup](../lyren/elaborate/owned_paths.md#moving-a-field). [EFF.FAIL.380, 382 and 389–391](../lyren/.x/tests/effects/failure/deferred.lyr) and [388](../lyren/.x/tests/effects/failure/deferred_work.lyr) check typed failures and [cleanup before a non-resuming handler](../lyren/elaborate/results.md#delayed-cleanup). [RUN.UNIT.331–342](../lyren/.x/tests/evaluation/units/cancellation.lyr) check the order of cleanup on cancellation, resumption and sibling failure. [RUN.UNIT.343–357](../lyren/.x/tests/evaluation/units/owned_collections.lyr) check [array and vec cleanup](../lyren/elaborate/owned_paths.md#array-elements), including a refused push | The generator still reports `unsupported input` for exclusive scalar loans in options. A selector cannot recover the type of `none` from the value. [Destructors](../lyren/elaborate/declarations.md#destructors) with more complex bodies after partial moves or with [suspending cleanup](../lyren/elaborate/results.md#delayed-cleanup) ([#3114](https://github.com/ubugeeei-prod/lyren/issues/3114)), and what [handlers](../lyren/elaborate/handlers.md) of a program do not take yet, as a box that goes to one |
| [Generator](../lyren/generate/) | Integers of [1 to 128 bits](../lyren/generate/exact.md), `nat` and `int` whose range is known, bools, texts, options, [sums](../lyren/generate/sums.md) and records at any types, boxes and cells with their drops, `f32` and `f64`, arrays and slices, arenas, `attempt`, generic functions and function values, also [kept in a sum, a record or an array](../lyren/generate/stored.md). [lyr build](../lyren/build/next.md#native-programs) makes a native program of a unit. [Wasm poll](../lyren/build/web/poll.md#choose-a-host) resumes timers and [named Promise imports](../lyren/build/web/promises.md). Both generated JS and a [custom host](../lyren/build/web/promises.md#supply-a-host) join in argument order when the second Promise finishes first. Review the two hosts in [#6388](https://github.com/ubugeeei-prod/lyren/issues/6388). [Worker builds](../lyren/build/web/workers.md) share plain mutexes. After `./x boot`, `node --test --test-concurrency=1 tests/compiler/wasm/poll/*.test.mjs` checks three workers, reuse across scopes, a final value of 31, [byte streams](../lyren/build/web/promises.md#stream-binary-data) and [UTF-8 streams](../lyren/build/web/promises.md#read-a-stream). The generated parent yields every 16 suspensions so a timer can cancel a stream of immediate replies. The [components job](../lyren/build/web/promises.md#test-browser-io) checks both hosts with TypeScript and runs Chromium, Firefox and WebKit for HTTP reads, [copying 70,001 bytes to a writable stream](../lyren/build/web/promises.md#write-a-stream) and cancellation. Owned captures still stay local. [Suite 41](../tests/compiler/placement/) checks the verdict for a short image or table and misaligned node offsets | Storage for a `nat` or an `int` that [nothing bounds](../lyren/elaborate/exact.md), whose row the checker infers. Loans of a record that owns a box and functions with an owner of their own in a sum, a record or an array, all unsupported today. [Addresses of raw pointers](../lyren/generate/lowering.md), since a `ptr t` is the value that it reaches (MEM.ADDR.003). Functions of more than 25 steps, which reach the limit on depth |
| [Shared owners](../lyren/elaborate/sharing.md) | [`spawn`](../lyren/.x/spec/29-concurrency.md#spawning-a-task) replaces `fork` in `env.core.task`. The [alias test](../tests/next/units/words_task.lyr) returns 42 with both `lyr exec --interpret` and `--native`. The checker follows [worker transfer](../lyren/.x/tests/ownership/sharing/workers.lyr) and [guards across waits](../lyren/.x/tests/ownership/sharing/transfers.lyr). The single-worker evaluator runs [strong and weak counts](../lyren/.x/tests/ownership/sharing/counts.lyr) through failure, spawn and cancellation. [Payload views](../lyren/.x/tests/ownership/sharing/views.lyr) let a child update a refined atomic cell or a [mutex](../lyren/.x/tests/ownership/sharing/guards.lyr) through an `arc`. [Native workers](../lyren/generate/counts.md#workers) share counts across direct captures, including one box or nested `arc`. [Declared destructors](../lyren/.x/tests/ownership/sharing/cleanup.lyr) run on the last strong release or a refused request. The checker tracks `log` on strong transfers. A child can [log on release](../tests/compiler/program/count_logs.lyr) even if a [sibling fails](../tests/compiler/program/count_cancel.lyr). [Local races](../lyren/.x/tests/ownership/sharing/races.lyr) release losers before delivering the winning handle. [Local joins](../lyren/.x/tests/ownership/sharing/joins.lyr) release held results on failure and cancellation, including [tuples, boxes, options and results](../lyren/.x/tests/ownership/sharing/contents.lyr). An [attempt](../lyren/.x/tests/ownership/sharing/attempts.lyr) preserves handles still live at the failing step. [Native mutexes](../lyren/generate/counts.md#local-mutexes) move cells and handles, release guards on each exit and poison a written mutex on failure. Workers share [plain mutexes](../lyren/generate/counts.md#shared-mutexes) by [loan](../tests/compiler/program/mutex_tasks.lyr) or [through an `arc`](../tests/compiler/program/shared_mutex.lyr). `mutex.lock` waits on the worker. [Recovery](../lyren/elaborate/mutexes.md#recovery) keeps the mutex locked through a declared check and [publishes the result](../tests/compiler/program/mutex_repair.lyr) to other workers. [Reader-writer locks](../lyren/elaborate/mutexes.md#reader-writer-locks) admit [concurrent readers and exclusive writers](../tests/compiler/program/rw_tasks.lyr). | Deeper ownership, destructor effects beyond `log`, shared atomic cells, parking waiters, [borrowed payload reads](../lyren/elaborate/mutexes.md#not-yet). See [#3111](https://github.com/ubugeeei-prod/lyren/issues/3111) |
| [Modules in S0](../lyren/modules/) | The filter `next_module` writes numbers of at most 32 bits, truth values, tuples, records, sums, options and results as S0. [Suite 67](../tests/compiler/modules/) exercises [one and two failures](../lyren/modules/README.md#two-failures) of a private function, nested handlers and selective `attempt` propagation as in [RUN.PROG.301 and 302](../lyren/.x/tests/evaluation/programs/requests.lyr). | Non-tail propagation of a failure with `?`, anonymous sums `(t \| e)` for a single `attempt` over two failures, and failures across the public border |
| [Values at build time](../lyren/elaborate/stages.md) | `comptime e` and `(n : comptime t)` for integers, truth values, texts, options, results, sums, records, arrays and pure functions. The reference evaluator gives the values between the checks and the run or the generator, as [EFF.STAGE](../lyren/.x/tests/effects/staging/values.lyr) shows. After `./x boot`, the [native replay](../lyren/.x/tests/README.md) of [EFF.STAGE.059 and 083](../lyren/.x/tests/effects/staging/composed.lyr) gives `107` and `(20, 12)` for returned clauses under a shadowing local. [Clauses that name locals of their maker](../lyren/.x/tests/effects/staging/captures.lyr) run natively with those values | The type of a captured text or `none` that only the checker knows, as for `let s := name n;` in a maker, unsupported in [clause literals](../lyren/generate/stored.md#from-the-build). Floating numbers other than `f32` and `f64` in native code, tables that a loop fills, and an index computed by a call, which needs a round that evaluates before the types that use it. The specification has yet to say how many steps a build may take and which effects it admits |
| [Syntax](../lyren/syntax/) and [editor](../lyren/lsp/) | Lossless trees with recovery, both formatters, diagnostics, hover, definitions and references | Names in normal form: `é` composed and decomposed are two names today ([#77](https://github.com/ubugeeei-prod/lyren/issues/77)). Operator declarations with a partial order. Rename, and completion of names in scope ([#18](https://github.com/ubugeeei-prod/lyren/issues/18)) |
| [Compile errors](../qy/error/README.md) | Subagents score what `lyr check` says about 30 mistakes, nine of them from [recorded sessions](../qy/error/README.md#record-real-mistakes), and the [history](../qy/error/history.md) lists the worst messages | Improve `owned_text`, `unseen_end` and `wrong_argument`, the worst messages of round 16 after that of an unlisted effect, which names it since. Give a [reason](../lyren/elaborate/README.md#reasons) to the errors that still have none, most of them type errors |
| [Dependent checker](../lyren/compiler/dependent/) | [Levels, higher kinds and higher ranks](../lyren/compiler/dependent/polymorphism.md), dependent pairs, [sums with induction](../lyren/compiler/dependent/sums.md), [in parameters of older sums](../lyren/compiler/dependent/sums.md#nested-types) and [with paths](../lyren/compiler/dependent/sums.md#sums-with-paths), [paths by points, with an induction that computes along them and closes boxes](../lyren/compiler/dependent/paths.md), [paths between equivalent types](../lyren/compiler/dependent/paths.md#equal-types), which move values by the map, [sums, products and orders of `nat`](../lyren/compiler/dependent/numbers.md) that compute, [proofs of orders](../lyren/.x/spec/12-kernel.md#proofs-of-orders), [function types with effects](../lyren/compiler/dependent/rows.md) and the [faces](../lyren/compiler/dependent/faces.md) of the cubical core. [Opaque](../lyren/compiler/dependent/README.md#opaque-definitions) laws keep a library cheap to check. Another tool can hand over [many units](../lyren/compiler/dependent/requests.md) and get a verdict with its own place for each. Start from the [examples](../lyren/compiler/examples/README.md#dependent-checker) | The [plan for higher sums and univalence](../lyren/compiler/dependent/cubical.md). [Nested types](../lyren/compiler/dependent/sums.md#nested-types) are refused inside a sum that has some itself, in sums with paths and where a later input mentions them. The kernel checks [lexical lookups and nested multipliers](../tests/compiler/evidence/usages.md#lexical-scope-and-nested-multipliers) alongside [source demand](../lyren/compiler/dependent/trusted.md#source-demand) and the [normal form](../lyren/.x/spec/12-kernel.md#usage-in-a-normal-form). It checks [binder extensions and selected visits](../tests/compiler/evidence/usages.md#bindings-and-visits). It tracks the [active scope and call arguments](../tests/compiler/evidence/usages.md#active-scope-and-call-arguments). It [checks inferred erasure](../tests/compiler/evidence/usages.md#inferred-erasure) against demand. It compares [written quantities](../tests/compiler/evidence/usages.md#written-quantities) with the binder keys and checks [symbolic substitution](../tests/compiler/evidence/usages.md#symbolic-substitution) on fresh keys. It checks [argument bindings](../tests/compiler/evidence/usages.md#argument-bindings) against their callers. Suite 20 checks [renaming under a binder](../tests/compiler/evidence/usages.md#renaming-under-a-binder) in substitution. When comparing binders it checks [both renamings](../tests/compiler/evidence/usages.md#comparing-two-binders) and their [fresh key](../tests/compiler/evidence/usages.md#a-variable-from-outside). For [function eta](../tests/compiler/evidence/usages.md#function-eta) it checks the fresh input and recognizes a variable forwarded unchanged. Other visits remain in the [trusted base](../lyren/compiler/dependent/trusted.md#what-the-kernel-cannot-see) ([#12](https://github.com/ubugeeei-prod/lyren/issues/12)) |
| [Tono](../tono/) | Search with laws, induction, [chains of natural facts](../tono/README.md#differences), proofs by [cases](../tono/README.md#cases) and [bounds](../tono/bounds.md) of naturals and integers that divide and multiply. It proves the usual [goals of a program](../tono/goals.md) about indices, slices and overflow from 8 to 64 bits | The [prover](../lyren/prove/README.md) of the next-dialect checker asks it about each index of an array, each divisor, each count of a shift and each conversion to a narrower type. A place without a proof is checked when the program runs, where the row names the failure. A range and the length of a slice have to follow. Such a proof counts only if a [second replay](../lyren/audit/README.md) confirms it, and [suite 73](../tests/compiler/audit/README.md) replays confirmed prover proof frames (request `P` of the settling filter) in the dependent kernel in CI. The kernel checks every proof about [naturals](../tono/kernel.md#naturals-in-the-kernel) and [integers](../tono/kernel.md#integers-in-the-kernel), also by cases. It has no term for [cases over eight bits](../tono/kernel.md#what-the-kernel-lacks) or for other connectives than `or` |
| [Coda](../coda/) | A verifier, an interpreter with [threads and race detection](../coda/graph/threads.md), a Wasm compiler and passes over a [graph of blocks](../coda/graph/README.md), cancellation of [integer offsets](../tests/compiler/coda/graph/modules/offsets.coda) in `fold`, a [reader of C0 programs](../coda/lift/README.md) and programs for [macOS on aarch64](../coda/arch/aarch64/README.md#programs) and [Linux on x86-64](../coda/arch/x64/README.md), and [components](../coda/component/README.md) with only what their world reaches, also [of a source](../lyren/build/next.md#components) with `lyr build --world`, and [commands of WASI](../lyren/build/wasm.md#the-full-dialect) from the full dialect | The tools [read and write Wire v2](../coda/graph/wire.md) also with [trees](../coda/graph/roots.md). `verify`, `coda_dis`, `coda_asm` and `evaluate` know [owned memory](../coda/graph/owned.md) too, and [`lower`](../coda/ownership/README.md) makes a module without it. [`coda_dis`](../coda/graph/dis.md) prints its text and [`coda_asm`](../coda/graph/asm.md) reads it, with names in ASCII only. It is the only format since [phase 5](../coda/.x/spec/roadmap.md#4-phased-migration-plan). Programs for macOS start [threads](../coda/system/README.md#threads). Lowering [`wait` and `wake`](../coda/graph/threads.md#sleep) there, and [threads](../coda/graph/threads.md#the-other-tools) for the other targets, remains open. Any row of the [plan](../coda/optimizations.md) whose step is done. Results, options, lists and records at the boundary of a component, and a target of `.config.lyr` with a world. Files and [connections](../lyren/build/wasm.md#connections) of a component of WASI 0.2, and [workers](../lyren/generate/turns.md#tasks-on-other-workers) for all three kinds of command. The rules on words have [proofs for every width](../coda/rules/README.md). Those on [intervals](../coda/graph/bounds.md) do not yet, but for shifts with a sign, and a proof of a rule on blocks needs their meaning in the checker first |
| [Standard library](../lyren/std/) | S0 packages for text, numbers, collections, encodings, checksums and time, and the first [modules of the next dialect](../lyren/std/next/README.md). [Sample tests](../lyren/std/next/sample.md#every-row) can run every row within a limit, and a miss gets smaller by [two numbers at once](../lyren/std/next/sample.md#two-numbers-at-once) | Modules of steps 7, 8, 9 and 11 of the [plan](../lyren/std/surface.md#order-of-work) do not touch each other. What programs reach for first has [an order of its own](../lyren/std/core.md#where-to-pick-up), where [`net.url.parse`](../lyren/std/next/url.md) lends the parts of a URL, and `join` and `resolve` are next. The [functional library](../lyren/std/functional.md) has its own order |
| [Conformance cases](../lyren/.x/tests/) | The cases that claim a pass, replayed by every stage that they name. The [numeral cases](../lyren/.x/tests/inference/application/numerals.lyr) pass checking, and both the evaluator and native code give `true` for INF.APP.038 and `(8, true)` for INF.APP.042. A report shows for [each draft rule](../.x/coverage.md#rules-and-their-evidence) the case that it accepts and the one that it rejects | A pending case, or a rule that lacks a side in that report, after checking its intent, see [which dialect to use](../tests/README.md#which-dialect-to-use) |
| [Coverage and mutation tests](../lyren/test/) | `lyr test --coverage` shows the [branches](../lyren/test/coverage.md) of the code under test that no suite takes, and `lyr test --mutate` the [changes](../lyren/test/mutation.md) of it that none notices, in S0 and in the full dialect. With [`seeds=4` and `--seeds=4`](../lyren/std/flags/spec.lyr), `lyr test --mutate //std/flags:spec` reports no survivors and `--coverage` shows no missed branches | Cases for the survivors of a package. The remaining changes in [CSV](../lyren/std/encoding/README.md#what-the-csv-suite-leaves) and [collections](../lyren/std/collections/README.md#what-the-suite-leaves) give the same answers. Suites in the full dialect that pass as native programs and come to a limit of the [evaluator](../lyren/test/mutation.md#the-full-dialect), which `--coverage` and `--mutate` still refuse. A run of only those cases that take the changed branch, since the slowest suites of `std/regex` need 10 to 20 seconds each |
| [Fuzzing](../lyren/fuzz/) | `lyr fuzz lsp_parse\|lsp_check\|fmt_next` on drawn sources and `native` on drawn programs that own memory, 64 runs per target in CI | More seeds outside CI, a smaller source from a failing filter, and more shapes for [native programs](../lyren/fuzz/README.md#not-yet) |

The [recursive group filter](../lyren/elaborate/recursion.md) indexes
size-change graphs by caller and callee after the component search.
Composition follows the single possible source of each argument and
merges lists of graphs with matching endpoints. [Suite 43](../tests/compiler/recursion/)
reaches `limit calls@75624` after 96 rings of ten two-input functions.
When changing the order of graph meetings, check the first call site
in the two-function loop and the limits for one to four inputs.

The checker joins [loop back edges](../lyren/elaborate/updates.md#loop-headers)
separately from exits. Replay [MEM.PLACE.231–242](../lyren/.x/tests/ownership/places/iterations.lyr)
for moves and loans, [243–257](../lyren/.x/tests/ownership/places/iteration_states.lyr)
for state transfer and [258–275](../lyren/.x/tests/ownership/places/iteration_loans.lyr)
for shared and exclusive loans in the state. [Native loops](../lyren/generate/parts.md#loop-states)
also run [276–281](../lyren/.x/tests/ownership/places/iteration_states.lyr)
for evaluation order, a leading transition, a captured input and failure
while constructing a new state. The last two cases check destructor order
at each transition and on two exits with different moves.
250–252 cover cancellation and suspension on both engines.
Replay [282–289](../lyren/.x/tests/ownership/places/iteration_turns.lyr)
for [loop turns](../lyren/generate/turns.md#loop-parts), cancellation and child tasks.
[MEM.PLACE.290–299](../lyren/.x/tests/ownership/places/iteration_parts.lyr)
check [suspended tuple components and attempts](../lyren/interpret/ownership.md#turns-of-tasks)
on both engines. In 297 cancellation closes the new handle first and skips the
error arm. In 298–299 a loop ends the sequence under `let _ := with (attempt u8);`.
[RUN.UNIT.220](../lyren/.x/tests/evaluation/units/child_turns.lyr) checks nested
rounds and [431–442](../lyren/.x/tests/evaluation/units/nested_turns.lyr) cleanup.
[453–461](../lyren/.x/tests/evaluation/units/task_races.lyr) cover races and [512–521](../lyren/.x/tests/evaluation/units/task_results.lyr) nested races, conditional awaits and owned results.
[462–472](../lyren/.x/tests/evaluation/units/task_turns.lyr) cover nested scopes and [522–534](../lyren/.x/tests/evaluation/units/task_paths.lyr) spawns and awaits inside arms, attempts and allocation providers.
[539–557](../lyren/.x/tests/evaluation/units/task_handles.lyr) check selected handles, [593–616](../lyren/.x/tests/evaluation/units/group_values.lyr) returned joins and races, loans and cleanup, and [MEM.SHARE.614–620 and 625–633](../lyren/generate/turns.md#returned-groups) owned captures across match arms with padding per child, including nested groups.
[RUN.UNIT.473–479](../lyren/.x/tests/evaluation/units/operand_turns.lyr) check operand order, widths and cleanup across turns. RUN.UNIT.176 now gives 5.
Mixed groups in 480–506 check [turns](../lyren/.x/tests/evaluation/units/turns.lyr),
[cleanup](../lyren/.x/tests/evaluation/units/scopes.lyr) and [scopes inside local futures](../lyren/.x/tests/evaluation/units/futures.lyr).

The [names of the checker](../lyren/elaborate/limits.md#local-names) are found by a row
for each spelling, which also keeps the newest binding and the declaration. Suite 43
checks colliding names, restoring a shadowed input at binding 512 and hiding a caller's
input when checking a later declaration.

The [generator](../lyren/generate/limits.md#local-names) uses the last
push into a bucket as an upper bound on a local search. Keep the scope
floor and the current stack height in the search. Suite 41 checks both
shadowing and equal name sums in [runs_names](../tests/compiler/placement/runs.md).

The [C0 module linker](../lyren/bootstrap/c0/core/modules.lyr) resumes
allocation at the last alias of a name. [Suite 65](../tests/compiler/native/)
checks the last free row and the diagnostic positions in both layouts.

The [literal decoder](../lyren/syntax/literals.md#fragments) copies runs
of unchanged UTF-8. The [literal tests](../tests/compiler/syntax/literals.md)
check an exact fit, a prefix ending inside a scalar and a later error
that takes precedence over the full buffer.

The [source trimmer](../lyren/build/native/trim_main.lyr) reads pairs up to
the last byte of each 65,535-byte chunk.
[Suite 9](../tests/compiler/workspace/build.lyr) keeps a slash across the
last full chunk and another at EOF. It also splits `//` across two chunks.
The [scanner](../lyren/build/trim/trim.lyr) checks the transition from
`comment` to `leading` at a line feed.

An expected exclusive loan reaches a grouped call prefix and a local function
with a written result parameter. Replay [MEM.PLACE.046 and 047](../lyren/.x/tests/ownership/places/temporaries.lyr)
and [their controls](../lyren/.x/tests/ownership/places/call_results.lyr)
after `./x boot --jobs 1`. Both give `(6, 6)` in the evaluator and on Apple silicon.
An inferred local still needs a way to tell the generator which input lends.

The [evaluator](../lyren/interpret/ownership.md) keeps an owner that a call
lends into an option, a result or a letter, even when a local hides a
prelude word. [RUN.UNIT.318–329](../lyren/.x/tests/evaluation/units/lent_owners.lyr)
show it. RUN.UNIT.327 is the control. It moves the owner into the option,
so the next use of the owner is refused.

[Name planning](../lyren/coda/output.lyr) reserves `fn_<k>` numbers in
the empty output buffer on first use.
[`fn_slots`](../tests/compiler/coda/next/programs.txt)
checks the nine-digit boundary and a reservation by a later declaration.
A [module of 507 functions](../tests/compiler/coda/next/pairs.lyr) has
constants whose numbers take two bytes.
[Switch ordering](../lyren/coda/match_cases.lyr) borrows the value number
table before the writer starts.
[`switch_keys`](../tests/compiler/coda/next/union_programs.txt) checks
signed order in an inner switch and the arms of both switches.
[Failure columns](../lyren/coda/columns.lyr) borrow the same space between
switch sorts. [`fail_columns`](../tests/compiler/coda/next/failure_programs.txt)
checks interleaved fields and [`ref_columns`](../tests/compiler/coda/next/ref_programs.txt)
checks repeated callback signatures.
[Value lists](../lyren/coda/value_lists.lyr) keep links in reserved
prefixes until the last part arrives.
[`gathered_parts`](../tests/compiler/coda/next/ref_programs.txt) covers
an empty final argument and a default that reads earlier fields.
[Record defaults](../lyren/coda/adts.lyr) reuse earlier scalar bindings.
[`bound_fields`](../tests/compiler/coda/next/union_programs.txt) checks
the word offset across a unit and an override in a second construction.
[Projections](../lyren/coda/adts.lyr) count fixed scalars directly after
a full width check. [`projection_words`](../tests/compiler/coda/next/float_programs.txt)
crosses a unit and a pair in both a record and a labeled tuple.
[Record widths](../lyren/coda/types.lyr) share the same scalar classification
with signatures. [`fixed_words`](../tests/compiler/coda/next/float_programs.txt)
checks both halves of wide integers across empty and nested fields.
[Marked types](../lyren/elaborate/marked.lyr) resolve the outer link once.
[`inst_marks`](../tests/compiler/coda/next/instance_programs.txt) checks
substitution across two widths in Coda and
[`marked_loan`](../tests/compiler/modules/cases/values.txt) checks the
width under a loan in a written S0 module.
The [module writer](../lyren/modules/README.md#local-field-updates) now lowers
checked refinements and local record updates. After `./x boot`, build
`//driver:trim` and `//driver:plan` to exercise the string scanner and
[DFS marks](../lyren/build/visits/visits.lyr). Suite 67 checks the values and
refusals. The [generator](../lyren/generate/guards.md) keeps known effects
across passes with the same mechanism. A match statement can return several
updated records from its arms. See [the match cases](../tests/compiler/modules/cases/matches.txt)
for untouched records, shadowing and nested matches. Helpers return a single
updated record to direct callers. At the
[public border](../lyren/modules/README.md#public-record-updates)
an S0 caller passes `(update := p,)` and keeps the returned record. Suite 67
checks imported calls, stale callers and the refusal of inputs needing proof.

The [reactive library](../lyren/std/reactive/README.md#checked-transitions)
checks request settlement and notification consumption. Run
`lyr test //std/web:client_spec` for stale replies and repeated notifications.

Both generator filters use
[checked index arithmetic](../lyren/generate/arrays.md#lengths-that-a-call-finds).
[Suite 41](../tests/compiler/placement/lists/index.txt) exercises array lengths
and `fin` bounds without a prior check.
[TYP.INDEX.047 and 056–058](../lyren/.x/tests/types/indices/explicit.lyr) check
explicit lengths, shadowing and bounds in [replay](../lyren/.x/tests/reproduce.md).
Arrays inside tuples, options, boxes or `ref` still cannot supply that length.
The [hexadecimal reader](../lyren/std/num/words/hex.lyr) returns `option u4`.
[literal_hex](../tests/compiler/placement/values/literal_hex.lyr) checks both
letter cases in a word and in a wider numeral.

The [frame graph](../lyren/coda/frame_graph.lyr) finds strongly connected
components first for declarations, then for Wire calls after resolving
their targets. Both searches keep the return path in the same table.
[Suite 75](../tests/compiler/coda/next/README.md) checks intersecting
cycles, a chain of 512 functions, four live frames and shared buckets.
The [tree scan](../lyren/coda/frame_scan.lyr) before them borrows that table too,
for the edges below each imported name. [`linked_depth` and
`linked_edges`](../tests/compiler/coda/next/linked_refusals.txt) check that a second
use still meets both limits. [`linked_ring`](../tests/compiler/coda/next/instance_programs.txt)
needs the borrowed table cleared before the search for cycles.
The [worklist](../lyren/coda/instances.lyr) uses later numeric indices,
nominal owners and known callees to narrow the search for specializations.
The [instance cases](../tests/compiler/coda/next/instance_programs.txt)
check reuse across declarations and colliding array lengths.
The [lowerer](../lyren/coda/README.md#files) sums table sizes within each region.
[`inst_layout`](../tests/compiler/coda/next/instance_programs.txt) keeps
a wide value in a frame while a second instance captures string literals.
Between the two graph traversals, the [literal pool](../lyren/coda/data.lyr)
uses the same space to look up decoded strings.
[`str_data_slots`](../tests/compiler/coda/next/string_programs.txt) checks
that three strings with the same starting slot keep their first addresses.
The [P2 scan](../lyren/coda/ref_plan.lyr) tracks two visits per declaration.
[`ref_visits`](../tests/compiler/coda/next/ref_programs.txt) checks a function
that reaches flat memory through both a sum and a record.
The [table of arrows that need tags](../lyren/coda/refs.lyr) looks past
plain arguments for a bound or a declaration. A second bucket spreads
bounds spaced 254 apart. The [planner](../lyren/coda/ref_plan.lyr)
links rows with the same key in order. [`ref_domains`, `ref_prefix` and
`ref_alternate`](../tests/compiler/coda/next/ref_programs.txt) check that
even a collision on both choices leaves one `tail_ref`.
The [closure dispatchers](../lyren/coda/closure_emit.lyr) reuse that
classification when it spends no checker steps and allocates no types.
[`ref_dispatch`](../tests/compiler/coda/next/ref_programs.txt) puts
32-bit and 64-bit results under the same dispatch key.
The [P2 scan](../lyren/coda/ref_plan.lyr) skips plain inputs when
locating a frame move. [`ref_frame`](../tests/compiler/coda/next/ref_programs.txt)
checks a final array input and a single signature with twenty inputs.
[Validation](../lyren/coda/types.lyr) skips unused widths on plain arrow
suffixes with an empty tag table.
[`callback_width`](../tests/compiler/coda/next/refusals.txt) checks the
diagnostic at a lambda with a final `u128` input.
The [signature table](../lyren/coda/refs.lyr) indexes P2 callbacks and
Wire v2 functions in its existing 8 KiB.
[`ref_signatures`](../tests/compiler/coda/next/ref_programs.txt) checks
two callback types that agree on all 32 hash bits.
The [Wire v2 constant table](../lyren/coda/wire2.lyr) mixes the high half
of a value into the probe sequence.
[`wire_constants`](../tests/compiler/coda/next/programs.txt) reuses a
value after two collisions with the same increment.
The [Wire v2 table sort](../lyren/coda/wire2_tables.lyr) merges ordered
runs using the constant slots after the last function. Name keys use
the common prefix with a pivot for each initial byte.
[`wire_prefixes`](../tests/compiler/coda/next/string_programs.txt)
checks both sides of the pivot and two names tied on the key.
[`wire_order`](../tests/compiler/coda/next/programs.txt) checks a prefix
and two names whose byte and little-endian orders disagree.
The [owner cycle search](../lyren/coda/owner_cycles.lyr) records its root
alongside the visited declarations.
[`kept_inner_box`](../tests/compiler/coda/next/entry_refusals.lyr)
checks that a second search can start at a type reached by the first.
The [closure table](../lyren/coda/closures.lyr) indexes entries in chains
without changing tag order.
[`fn_targets`](../tests/compiler/coda/next/closure_programs.txt) distinguishes
three partial applications in one chain.
[Capture scans](../lyren/coda/captures.lyr) mark the clause on the first
local reference. [`inst_captures`](../tests/compiler/coda/next/instance_programs.txt)
checks that nested lambdas capture their inputs again in a second instance.
[Dispatcher registration](../lyren/coda/closures.lyr) appends entries in
comparison order. [`ref_registry`](../tests/compiler/coda/next/ref_programs.txt)
checks that six calls sharing one bucket use exactly three dispatchers.
After lambda lowering, [dispatchers](../lyren/coda/dispatch.lyr) reuse the
capture table to group candidates by arrow key.
[`fn_candidates`](../tests/compiler/coda/next/closure_programs.txt) exercises
collisions and partial applications added during the first pass.

The [x86-64 lowerer](../coda/arch/x64/README.md#registers) uses 32-bit
register moves for i32 values. [Suite 69](../tests/compiler/coda/linux/README.md#mistakes)
checks that a cycle of moves and a 64-bit operand keep both halves.

The [Wire v2 writer](../coda/graph/wire.md#the-way-back) packs short
operand numbers with their opcode. [Suite 86](../tests/compiler/coda/wire/sink.txt)
checks the bytes and the refusals at the end of the section store.

After verification, [WebAssembly](../coda/graph/wasm.lyr) and the
[native lowerer](../coda/machine/revisit.lyr) [restore](../coda/graph/restore.lyr)
the tables of each function from its typed instructions. A native run that
reads a previous answer checks each function again.
[Suite 55](../tests/compiler/coda/machine/README.md#spots) compares both walks
with a fresh check. [Suite 83](../tests/compiler/coda/component/calls.txt)
uses the result of a call after the component has moved its callee.

[WebAssembly](../coda/graph/webassembly.md#one-place-for-many-functions)
keeps function addresses in the size table until it writes the bodies.
[Suite 3](../tests/compiler/coda/graph/compile.txt) fills all 4,096 rows.
[wasi_late_ref](../tests/compiler/coda/graph/wasi.txt) takes a reference to
the first function in the last one.
The scan also counts [shared constants](../coda/graph/pool.lyr).
[Suite 51](../tests/compiler/coda/graph/runs.md) checks literal lengths
against the encoder and globals before and after local sharing.
Its `brief_operands` cases test [use counts](../coda/graph/uses.lyr)
across a two-result call, width changes and two uses of the same value.

[Room inputs](../coda/graph/webassembly.md#room) use the same addresses
to skip callers already known to need the room.
[shared_room](../tests/compiler/coda/graph/modules/shared_room.coda) passes
80, 16 or 15 bytes to a function that needs 16. The `asking` cases in
[passes.txt](../tests/compiler/coda/graph/passes.txt) check the order and
range of the changes to a block's level.

[Boolean results](../coda/graph/webassembly.md#shorter-instructions) can
lose bits at each exit. A function with none left needs no further walk.
[result_bits](../tests/compiler/coda/graph/modules/result_bits.coda) in
[brief.txt](../tests/compiler/coda/graph/brief.txt) distinguishes 1 from 7
in the first and eighth results across tail calls.
Within a function, only a changed input of a block already visited calls
for another sweep. In [brief](../tests/compiler/coda/graph/modules/brief.coda),
`carried` sends 7 around a loop and `backwards` passes it twice to an
earlier block. Both must distinguish 7 from 1 after the second transfer.

The [allocator](../coda/machine/needs.lyr) looks for uses from above only
among values numbered before the last block.
[Suite 55](../tests/compiler/coda/machine/README.md#wrong-allocators) checks
the last eligible value in two blocks and links to earlier uses and incoming edges.

Without vector pairs the [allocator](../coda/machine/spots.lyr) can free a
spot at the last use and choose a single result directly.
[Suite 55](../tests/compiler/coda/machine/README.md#wrong-allocators) checks
calls with zero and two results and a value needed on the next turn of a loop.

The [allocator](../coda/machine/README.md#how-a-spot-is-chosen) records the
first call in each block while collecting wishes. The search for reads across
calls resumes behind that call. [Suite 3](../tests/compiler/coda/graph/README.md#operand-places)
checks all four call forms. Both walks take one result per literal or plain
word operation. [Suite 55](../tests/compiler/coda/machine/README.md) checks
both operands across a call and the recorded result range.

[Register weights](../coda/machine/weights.lyr) are computed on the first
search for a register to take from another value. [Suite 55](../tests/compiler/coda/machine/README.md#spots)
checks that the next function gets its own weights even with a function
that needs none between them.

The allocator clears the [last use table](../coda/machine/lasts.lyr) once
per function.
On [x86-64](../coda/arch/x64/README.md#words-that-are-the-bits-of-a-float)
and aarch64 the search for
[words that hold floats](../coda/machine/README.md#words-that-are-bits-of-floats)
waits for the lists of live inputs and skips functions without floats or vectors.
[Suite 55](../tests/compiler/coda/machine/README.md#wrong-lowerers) checks
the choice with no floats and with one. [Suite 69](../tests/compiler/coda/linux/README.md#mistakes)
checks a word that lives across a call in a different block.

The [allocator](../coda/machine/spots.lyr) releases operands in one walk
when the function has no pairs. [Suite 55](../tests/compiler/coda/machine/README.md#wrong-allocators)
checks the inputs of a block and the results of its instructions separately.
The [Linux feature cases](../tests/compiler/coda/linux/features.txt) exercise
the same functions with and without AVX2.

The [lowerer](../coda/machine/operands.lyr) uses the operand offsets of the
[Coda tables](../coda/graph/measures.lyr) and resumes at the end of each
range. [Suite 3](../tests/compiler/coda/graph/README.md#operand-places) checks
the graph and machine walks, empty ranges and both calls through a reference.
The allocator only checks for a reference when the operand range starts
eight bytes in. The suite also checks an owned `free` at that offset.

The [witness](../coda/machine/README.md#witness) checks for collisions
among values defined together. Only earlier values can lose their spots.
[Suite 55](../tests/compiler/coda/machine/README.md#spots) hides the register
of a single constant or the last block input from the frame and makes two
block inputs collide. Each mistake must be refused at its definition.

The [split move](../coda/graph/tails.md#repeated-literals) reserves room for
repeated literals in Wire v2. [Suite 86](../tests/compiler/coda/wire/README.md#the-way-back)
checks an exact fit and [the build test](../lyren/build/tests/README.md)
again expects both lowerers to take `next_generate`.

The [switch walk](../coda/machine/README.md#where-values-live) skips a
block unless its body can define both the comparison and a later value.
[Suite 55](../tests/compiler/coda/machine/README.md#wrong-lowerers) checks
the final block with exactly one sum after the comparison.

The [Coda passes](../coda/graph/README.md#optimize-a-module) reuse dominating
quotients and recognize two integer reductions. `inputs` revisits users of changed
values, keeps one argument per agreeing prefix and shortens chains in reverse.
Keep shortcuts separate from edge links. [Suite 52](../tests/compiler/coda/graph/apart.lyr)
drops 3,200 inputs in one chain and 3,001 in each of eight with a common exit.
[Three results](../tests/compiler/coda/graph/modules/join_inputs.coda) test what stays.
[Case 1](../tests/compiler/coda/graph/modules/paired_prefix.coda) gives
[both halves](../coda/graph/shorter.md#halves-that-a-block-gets), the default only the lower.
[`r4094`](../tests/compiler/coda/graph/passes.txt) fills the block limit with one new literal.
[`uncalled`](../coda/graph/uncalled.lyr) scans each body at most once and stops when
all have a mark. A [tail target](../tests/compiler/coda/graph/modules/targets.coda)
stays until `dead` drops its unreachable caller block.
[Suite 3](../tests/compiler/coda/graph/README.md#operand-places) checks a lone entry
as its own dominator tree after another graph, and edge positions and counts
for jumps, switches and endings for owned memory and trees.

The [general dominator search](../coda/graph/flow.lyr) keeps the depth-first
tree and its postorder when every reachable edge starts in the subtree
of its target's parent. The [graph tests](../tests/compiler/coda/graph/paths.lyr)
check a cycle with and without a second entry at maximum depth. Below
64 blocks, the walk records extra predecessors and back edges in
[one list per block](../tests/compiler/coda/graph/README.md). Resolve
the predecessors before checking a back edge. In suite 52
`report fold` on [`s240`](../tests/compiler/coda/graph/apart.lyr) now
keeps all 1,044,960 cells within the step budget. Check the
[pass cases](../tests/compiler/coda/graph/README.md#passes) and compare
the final modules when changing [request sizes](../coda/graph/README.md#size-of-a-request).
The optimizer [keeps verified blocks](../coda/graph/files.md) for a first
function pass that fits. A pass returning 0 must leave the tables unchanged.
Compare final modules with and without [grouping](../coda/graph/groups.md)
when changing a pass or the writer. `ranges`, `share` and `dead` can use
changes before the writer sees them. Boot and `lyr build` ask for
[`wide`](../coda/graph/groups.md#a-wide-request) and a [wide turn](../coda/machine/README.md#a-wide-turn).
Price each pass for its worst case. If it carries something from one function to the
next, add that to [crew.md](../coda/graph/crew.md). For full-dialect
[reuse](../coda/graph/memo.md), add any new dependency outside a function to its
[key](../coda/graph/memo.lyr) and [remembered.txt](../tests/compiler/coda/graph/remembered.txt).
[kept.lyr](../tests/compiler/coda/graph/kept.lyr) checks size and relocation. Suite 89 checks [short records](../tests/compiler/coda/graph/remembered.md#short-records) in the shared log.

`fold` shares [product bits](../coda/graph/bounds.md#bits-of-a-word) and [repeated operands](../tests/compiler/coda/graph/modules/repeated_bits.coda) with `ranges` and [nested masks](../tests/compiler/coda/graph/dependences.md#nested-masks) with `affine`.
`ranges` uses [doubled indices](../coda/graph/bounds.md#scalar-evolution), [affine products](../coda/graph/bounds.md#products-of-affine-forms) with [tagged factors](../tests/compiler/coda/graph/runs.md#tagged-products),
[scaled tags](../tests/compiler/coda/graph/dependences.md#scaled-tags) and [slices](../coda/graph/bounds.md#bit-slices) in [loops](../tests/compiler/coda/graph/loops.md).
It recovers [indices from tagged sums](../coda/graph/bounds.md#aligned-addresses) and [scattered fields](../coda/graph/bounds.md#separated-bits). It bounds [differences](../tests/compiler/coda/graph/loops.md#path-differences) on each path.
Suite 52 checks [unsigned order](../tests/compiler/coda/graph/loops.md#unsigned-order) and [minimum trip counts](../tests/compiler/coda/graph/loops.md#minimum-trip-counts) at wraps, including [stepped inputs](../tests/compiler/coda/graph/loops.md#stepped-inputs) and [tagged operands](../coda/graph/checks.md#tagged-operands).
`loads` recognizes [equal fields](../tests/compiler/coda/graph/forward.md#equal-fields), tracks [five widths](../tests/compiler/coda/graph/forward.md#five-widths) and keeps [disjoint fields](../tests/compiler/coda/graph/forward.md#disjoint-fields) across [plain stores](../tests/compiler/coda/graph/forward.md#store-widths). `share` and `checks` [count readers](../coda/graph/use_counts.lyr). `share` can [recover a base](../coda/graph/shorter.md#recovering-a-base), including [tagged bases](../coda/graph/shorter.md#tagged-bases). `gather` recognizes [tagged byte addresses](../coda/graph/checks.md#tagged-byte-addresses) and [covered bytes](../tests/compiler/coda/graph/runs.md#covered-bytes). `checks` compares [masked](../coda/graph/checks.md#masked-fields), [shifted](../coda/graph/checks.md#shifted-fields) and [scaled fields](../coda/graph/checks.md#scaled-fields) across [repeated wraps](../coda/graph/checks.md#repeated-wraps) and proves [scaled accesses](../coda/graph/checks.md#scaled-accesses) safe with [dominating checks](../coda/graph/checks.md#dominating-checks) or [earlier accesses](../coda/graph/checks.md#bounds-from-accesses).
[Loop copies](../coda/graph/vectors.md#loops-in-lanes) bound [relative gaps](../tests/compiler/coda/graph/loops.md#relative-gaps) and keep their [stride](../tests/compiler/coda/graph/loops.md#strided-gaps) [across zero](../tests/compiler/coda/graph/loops.md#cyclic-gaps) and [multiple wraps](../tests/compiler/coda/graph/loops.md#wrapped-gaps). For [independent strides](../tests/compiler/coda/graph/loops.md#independent-strides), combine [masked bases](../tests/compiler/coda/graph/loops.md#masked-bases), [address steps](../tests/compiler/coda/graph/loops.md#address-steps) and [finite strides](../tests/compiler/coda/graph/dependences.md#finite-strides) to check [equal starts](../tests/compiler/coda/graph/dependences.md#equal-starts).
`ahead` and `abreast` bound [tagged limits](../coda/graph/checks.md#tagged-limits) and [tagged peaks](../coda/graph/checks.md#tagged-peaks). `abreast` uses [scaled starts](../tests/compiler/coda/graph/dependences.md#scaled-starts), [literal fields](../tests/compiler/coda/graph/dependences.md#literal-fields), [intervals](../tests/compiler/coda/graph/loops.md#bounded-addresses) and [residues](../tests/compiler/coda/graph/loops.md#masked-addresses) to skip [unusable copies](../tests/compiler/coda/graph/loops.md#unavoidable-dependences) and [share tests](../tests/compiler/coda/graph/loops.md#shared-tests).

The [lifter](../coda/lift/README.md) [counts names](../coda/lift/README.md#wire-v2), indexes function heads and marks
loops in the two frame records. The [reader](../coda/lift/image.lyr)
checks whole five-byte records. The [sweep](../coda/lift/functions.lyr)
and body walk read B0 opcodes directly. [Suite 62](../tests/compiler/coda/lift/)
checks truncated operands, the four kinds of entry and the inputs of
calls with unknown results. One unsigned interval checks known stack
effects. Two [edits to byte_keys](../tests/compiler/coda/lift/refused.txt)
reach the limit with a literal or a call.
The sweep records the range of callers waiting for each result in the space
of the segment counts. [`waiting`](../tests/compiler/coda/lift/programs/waiting.lyr)
needs callers both above and below the function that returns.
[Joins](../coda/lift/joins.lyr) keep only the prefix of frame slots
shared by all incoming ways. On the stack they count each differing
position once and remember the first. [Three ways through a tuple](../tests/compiler/coda/lift/programs/incoming.lyr)
test both numbers. The [edits to arms](../tests/compiler/coda/lift/)
check for old values after a reset, a gap and a join. The [walk](../coda/lift/body.lyr)
uses a literal offset directly unless a branch can reach the slot call
without passing through the literal. The [stack](../coda/lift/values.lyr)
updates its height and the value count together in that case.
[Two edits to turns](../tests/compiler/coda/lift/changed.txt) keep
words under a store, a read, an exchange and a call.
The [output routines](../coda/lift/out.lyr) tell the walk when it can
skip an operand list. [One call](../tests/compiler/coda/lift/programs/operands.lyr)
uses a shared literal and an input of the preceding join.
The stack reserves consecutive numbers for a group of inputs or results.
[A pair and a triple](../tests/compiler/coda/lift/programs/groups.lyr)
return above an earlier literal and go into one call together.
The [constant search](../coda/lift/wire.lyr) uses an odd increment per
key. [Four colliding words](../tests/compiler/coda/lift/programs/collisions.lyr)
exercise the wrap from the last slot to the first and repeated lookups.
After the last body, the [Wire v2 tables](../coda/lift/wire_tables.lyr)
borrow that space for four stable passes over large tables.
[`byte_keys`](../tests/compiler/coda/lift/programs/byte_keys.lyr) has all
octets in its constants, and the verifier refuses a wrong order.

[Profiles by function](../.x/profile/README.md) work for the programs of Lyren, Coda and
Tono. [Their first results](../.x/bench/functions.md) say what is left: `optimize` and
`lift` take most of a build. Compare every filter after a change to a pass. A `main` with
more than 20 blocks costs each function of a tool the place of its memory.

Before verification, [work.lyr](../coda/graph/work.lyr) uses the reader's
counts of direct calls per caller and callee. [Suite 52](../tests/compiler/coda/graph/priced.lyr)
compares the work for each function with a scan of its code, including
the first function that runs out of room for counts.
For [Wire v2](../coda/graph/wire.md#the-graph-of-a-module), the
[reader](../coda/graph/wire_cells.lyr) writes simple operations directly
after their literals. [A subtraction](../tests/compiler/coda/wire/wrapped.txt)
checks operand order, both halves of a charge and the place of a refusal.
The [integer reader](../coda/graph/wire.lyr) advances once for a whole
word when the frame has room and no copy is needed.
[Suite 85](../tests/compiler/coda/wire/README.md) checks each cut of the
string count and the bytes kept while reading a five-byte integer.
The [writer](../coda/graph/wire_order.lyr) reuses the constant slots
to merge runs of row numbers.
[Suite 86](../tests/compiler/coda/wire/README.md#the-way-back) checks
four runs and the largest left side of a merge.
The [block order](../coda/graph/wire_layout.lyr) lets the writer count
values in both formats together until a dominator stands too late. Only
passes leave such blocks, and `seek` a pair of them, see the
[guide of the suite](../tests/compiler/coda/wire/README.md#the-way-back).
While [gathering](../coda/graph/wire_gather.lyr) the writer records
literals in graph order. The [body](../coda/graph/wire_bodies.lyr) gets the cycle flag and
instruction counts from its layout.
[cycle_flags](../tests/compiler/coda/graph/modules/cycle_flags.coda)
checks a loop in front of its exit and another outside the reachable blocks.
The [writer](../coda/graph/wire.md#the-way-back) reuses function places
without owned memory and finds block ends while gathering.
[function_places](../tests/compiler/coda/graph/modules/function_places.coda)
checks the first definition after an import and two values on a default edge.
The [dependent specializer](../lyren/compiler/dependent/specialize.md#executing-on-real-inputs)
drops written zero inputs from calls to supplied operations. The S0 wrapper
takes the remaining scalars in order.
The [direct native path](../lyren/coda/README.md) takes staged `u64`
values. The [natural number checker](../lyren/compiler/dependent/numbers.md)
multiplies numerals a limb at a time and matches shared variables before
expanding ordered linear sums. [Part 23](../tests/compiler/evidence/README.md#numbers-of-the-kernel)
checks every pair in a square of 36 variables. Equality indexes products
of fresh variables once and matches 324 terms with their reversal using
325 free words. The [shared cases](../tests/compiler/evidence/shared.lyr)
check a product of 510 terms in both orders and its scalar multiples.
Scaling takes one pass over the coefficients after linking the terms.
Adding a normalized sum to itself now takes the linear scalar path.
Comparing the resulting shared normal form with itself is constant-time.
Adding a numeral on either side walks the terms in linear time and
handles the carry across a 784-term product. A variable or product on
the left searches the sum once. The
[product index](../lyren/compiler/dependent/monomials.lyr) also pairs
like terms when adding two sums, including 288 matches in an expansion
of 864 products. Multiplying a sum by one product visits each term once
after linking. Tests cover 784 terms of degree three and four. Two sums
over disjoint variables expand directly, including a product of three
12-term sums. When variables overlap, the index can group term pairs
before building any products. When the two lists agree, the index visits
each unordered pair once. Through degree four it cancels factors one
at a time. For longer products it removes common prefixes and checks
each variable once per remaining left list. The
[shared tests](../tests/compiler/evidence/shared.lyr) cover both a
single run and alternating factors in 324 products.
When the product of the coefficient totals
fits in one limb, the index stores one coefficient per distinct product.
Large products can [pack exponents](../lyren/compiler/dependent/products.lyr)
in a shared base one greater than the sum of the two maximum degrees
([#3927](https://github.com/ubugeeei-prod/lyren/issues/3927)).
[Suite 35](../tests/compiler/evidence/rows.lyr) checks squares and
rectangular products at the 13-variable limit in base five, the fallback
at 14 and a potential carry at degree 16.
When the degree bound leaves room, the checker reads the groups directly. The
[arena](../lyren/compiler/dependent/arena.lyr) uses the high bits of the
hash to share product tails. [The fourth power check](../tests/compiler/evidence/shared.lyr)
now covers 28 variables and 31,465 distinct products. The table can
shrink to one more slot than the pair bound. Each group checks its
own space before the result can overwrite an unread triple. With 29
variables the same comparison still runs out of space.

The [sum rules](../lyren/compiler/dependent/sums.md#sharing-a-closed-method)
reuse small closed motives and methods. Suite 35 checks a composition
of two folds with 80 additions each and a step that captures an input.
[Transparent calls](../lyren/compiler/dependent/trusted.md#delayed-unfolding)
can delay opening the body across explicit inputs. Suite 20 checks that
[the kernel](../lyren/compiler/dependent/kernel_calls.lyr) still catches
a wrong argument, even an unused one.

When comparing
[nested function types](../tests/compiler/evidence/usages.md#nested-function-types)
or [dependent pairs](../tests/compiler/evidence/usages.md#nested-pair-types),
the checker carries both renamings to the next input. Suite 20 checks
domains, usages and both labels of an inner pair with room for just
the outer variable and its two bindings.

When a long natural equality hides the right side of a goal for `refl`,
the [diagnostic](../lyren/compiler/dependent/paths.md#reading-a-long-equality-error)
can show a differing constant, a term on only one side or a differing
coefficient even when terms and factors move. It looks up at most one
product per side, so a later difference can still escape the preview.

In the full dialect, request `I` of the settling filter shows the
[index at each use](../lyren/elaborate/indices.md#reading-the-index-of-a-use)
after a unit checks. The two offsets point to the use and the binder.
With the marks from checker request `M`, request `J` adds
[argument equations](../lyren/elaborate/indices.md#reading-the-argument-equations)
for array lengths and `fin` bounds and points to indexes written in braces.
Use checker request `K` with the same `J` to see
[which arguments fixed an index](../lyren/elaborate/indices.md#which-argument-fixed-the-index)
and which confirmed a value already found. The same trace identifies
[the expected result and inner lengths](../lyren/elaborate/indices.md#matrix-dimensions)
when a call checks a matrix product.

Ownership, dependent types and effects come first. The
[roadmap](../lyren/.x/roadmap.md) says in which order they are finished and then
used in the tools, and [the ticks](../lyren/.x/tests/finish.md) say what has to
work. One command there counts how far each of the three is. The
[issues](https://github.com/ubugeeei-prod/lyren/issues) hold the other larger
goals. For work outside this table, follow the
[profile-to-test map](../lyren/.x/spec/01-profile.md) to the relevant contract
and examples. [CI coverage](../.x/coverage.md) describes how to read adapter
results.

## Decisions to build on

These were made without asking the owner first and can be opened again in the place that
the row names. Nothing waits for an answer.

| Decision | Where to read on |
| --- | --- |
| S0 goes away step by step. A workspace that names no dialect gets the full one, and the Playground runs it. Next are the forms and the guide, then programs that read, units, directories and the seed | [#4409](https://github.com/ubugeeei-prod/lyren/issues/4409) |
| The generator takes no more work on speed. Its unit is the longest one, and an image of B0 cannot get longer than 557,056 instructions without a faster process linker | [Its limits](../lyren/generate/limits.md#room-for-the-generator-itself) |
| `println`, `print` and `debug` are imported from `env.std.io`. The effect in a row stays `log` | [Output](../lyren/.x/spec/30-execution.md#output) |
| Every word of `env.core` needs an import. A file without one is refused with `N42`, and `lyr fix --write` adds it. The filters below `lyr` still know the words, so cases of the corpus and attacks stay short. The editor names a missing import only in a file that imports others | [Missing imports](../lyren/build/next.md#missing-imports) |
| A function has one form, `let f : a -> b -> c := \| x y -> …`, and no types where the checker finds them | [Contributing](CONTRIBUTING.md) |
| One import takes names from several modules, as `let env.core.(num.(u32), option.(none, some))`, and `lyr fmt` gathers the imports of a group in that form. Only the modules `env.core`, `env.std` and `env.deps` let a plain name in a list mean a whole module | [Lists of imports](../lyren/.x/spec/17-library.md#lists-of-imports) |
| `with HANDLER` at the end of a line handles what the block below it does. A handler has no parentheses around the program | [Handlers](../lyren/.x/spec/03-syntax.md#layout-of-sequences) |
| S0 gets no new features. C0 only gets repairs | [#4409](https://github.com/ubugeeei-prod/lyren/issues/4409) |
| An owner without a name that is lent to a call lives to the end of the expression around the call where the result may keep the loan. A loan that has to last longer needs a name for its owner | [Owners without a name](../lyren/.x/spec/26-destruction.md), [#5196](https://github.com/ubugeeei-prod/lyren/issues/5196) |
| There is one text type, `str`, whose loan is `ref str`. The array that grows is `vec`, and `vector` stays a word of mathematics | [#4502](https://github.com/ubugeeei-prod/lyren/issues/4502) |
| A page of `env.std.html` is a program: an element handles the messages of its block, and attributes are lines of the block. Trees as values were not taken. A view can also be HTML in `"""`: `show` takes a [template](../lyren/elaborate/templates.md), and what a hole can hold depends on its place on the page. `env.std.sql` takes its statements in the same way. No library can refuse a fixed text at compile time yet, so a hole without a safe meaning shows the word `misplaced` | [html.md](../lyren/std/next/html.md) |

A pull request whose author asks to wait stays open and is kept free of conflicts:
[#3935](https://github.com/ubugeeei-prod/lyren/pull/3935) waits for measurements and
[#3569](https://github.com/ubugeeei-prod/lyren/pull/3569) follows the steps of its design.

### Started and not finished

Written on the evening of 28 December 2026. Each pull request says what is done, what is
missing and how to go on. Take a row by a comment there.

| Work | Next step |
| --- | --- |
| A unit of the full dialect may have 65,520 nodes, 65,536 tokens and 262,143 bytes with everything that it imports, twice what it had before [#4949](https://github.com/ubugeeei-prod/lyren/issues/4949). A larger program meets another limit first | That is one of the [checker](../lyren/elaborate/limits.md), as 32,768 types or 400,000 steps, a [limit of the generator](../lyren/generate/limits.md), or `limit steps` for the calls that Coda counts |
| All matches of a regex can take 450 times the instructions that they took in S0 | `fold`, `split` and `replace` take [linear time](../lyren/std/regex/design.md#all-matches) now, as [steady](../tests/next/regex/steady.lyr) shows. A loop of `after` can still read the text again for each match. [#5009](https://github.com/ubugeeei-prod/lyren/pull/5009) was written for the engine before |
| The library leaves S0 | [#4982](https://github.com/ubugeeei-prod/lyren/pull/4982) moves csv. Then `num`, the rest of `encoding`, and the order in [#4409](https://github.com/ubugeeei-prod/lyren/issues/4409) |
| A list of clauses has its bars in its column, and a single clause needs none | Land [#4928](https://github.com/ubugeeei-prod/lyren/pull/4928), then [#5023](https://github.com/ubugeeei-prod/lyren/pull/5023) |
| `=` compares wherever a `bool` is expected, also behind a loan | [#5024](https://github.com/ubugeeei-prod/lyren/pull/5024), [#5025](https://github.com/ubugeeei-prod/lyren/pull/5025) and [#5026](https://github.com/ubugeeei-prod/lyren/pull/5026) are drafts that never ran. #5025 accepts three guards that are refused today |
| Every system: the suites still name programs by the paths of Debian and macOS | [#5033](https://github.com/ubugeeei-prod/lyren/issues/5033) for Linux, [#4868](https://github.com/ubugeeei-prod/lyren/issues/4868) for Windows |
| A template and a browser read some odd fixed texts differently | [#4986](https://github.com/ubugeeei-prod/lyren/pull/4986) needs its comparison with real browsers |
| Coda has little room for larger modules | [#5028](https://github.com/ubugeeei-prod/lyren/pull/5028) crashes on macOS with 32 MiB |
| Missing imports are errors in files. Blocks of the guide that only show a source, code on the site outside Markdown, and editor documents without any import are not checked | [Missing imports](../lyren/build/next.md#missing-imports) |

## Land a change

- CI runs every suite on each push of a pull request in about seven minutes. The first
  failure [ends its job](../.x/ci/README.md), so more may be wrong than the log shows.
  Run the formatter and the suite that covers your change, then push. Only the
  [browser suite](../tests/compiler/browser/README.md#run) waits for the merge.
  If you change a page of the book, start it by hand. A branch without a pull
  request gets no run, and neither does
  [a pull request with a conflict](CONTRIBUTING.md#what-ci-runs).
- Rebase on main right before the merge. A new shard stands at its alphabetical
  place in [the lists](../lyren/.x/tests/README.md#where-to-add-a-case). No total is
  written down, so two pull requests with new cases seldom meet in a conflict.
  A case that names a rule can move the line of
  [rules with evidence](../.x/coverage.md#rules-and-their-evidence).
- A changed message, offset or listing has other readers. Search for its exact
  text before you push.
