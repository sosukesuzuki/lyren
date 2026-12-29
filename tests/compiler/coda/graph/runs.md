# Runs of a module

[Suite 51](runs.lyr) reads [runs.txt](runs.txt) and [arithmetic.txt](arithmetic.txt)
with [pure_runs](requests.lyr). Each line is `NAME | MODULE | REQUEST |
ANSWER`, a [request](../../../../coda/graph/README.md#run-a-module) to the interpreter
and the whole answer. The answers were worked out from the rules by hand, including the
fuel: `sum 5` takes two transitions before its loop, five a round and two after it.

The WebAssembly compiler takes a module without the request. For a fixed
fixture, [compiled_fixture](modules.lyr) leaves its output beside
`of.NAME.cw` in the private directory of this run. Each request starts the
engine anew with its own input and checks the full answer. Generated modules,
expected refusals, WASI programs and altered compilers still run the compiler
for each case.

Put new pure arithmetic cases in the second table. Both tables go through
the same passes, word splitting, machine model and program suites. Each
starts its own row count, preserving the lanes of the first table.
The C entries used by the machine model cannot supply a budget for
`chk` in any function. For an equivalent control with a trapping edge
see `loop` in [packed_fields](modules/packed_fields.coda).

The lines of [actions.txt](actions.txt), [remaining_actions.txt](remaining_actions.txt),
[access_actions.txt](access_actions.txt) and [loop_actions.txt](loop_actions.txt)
have the same form. Their modules have
[actions](../../../../coda/graph/README.md#actions) and run in both the interpreter and
the WebAssembly engine, except requests with a budget of their own (whose compiled
modules use the default budget). [Suite 64](../machine/README.md#programs) starts them
as programs. A request there can end with `< TEXT` for what the module reads, and then
with `> TEXT` for what it writes. An answer has a second line behind `; ` if the module
spent units:

```text
pay_exact | effects | 100/40 pay 3 > ABC | return 3; spent 40
```

The lines of [sends.txt](sends.txt) have this form as well. Their module
[sends](modules/sends.coda) uses `send` and `stop`, which the engine and the model of
aarch64 do not have. So suite 51 asks only the interpreter, also after the passes and
with halves, and [suite 69](../linux/README.md) starts them as programs.

Use [flat.txt](flat.txt) for runs with flat memory, including [flat](modules/flat.coda)
with `load16`, `load64`, `store16`, `store64`, `copy` and `fill`. Even a pure export
of [use_counts](modules/use_counts.coda) belongs here. A module for one pass that writes
its accesses in another form has its runs in [rewrites.txt](rewrites.txt), and they go the same
ways. For both pure tables the
[machine model](../machine/README.md) lowers every export as an entry for C,
which cannot provide memory for a sibling export. The interpreter and the engine
run them. Each run is also wrapped as a program for WASI. With the line `adapter` the memory of such a program can grow, so the program checks the ends of its ranges itself, and also each address that can lie behind the memory. The suite adds a page to one and builds that compiler with a limit one byte too far, and the engine has to notice it. Another compiler forgets to [give back](../../../../coda/graph/wasi_streams.lyr) the bytes that a program lends to its host. [flat.lyr](flat.lyr) holds each write to
a rule for the single byte: it is the new one where the action writes, and else the old one.
After a trap all 65,536 are the old ones. Its addresses and counts are drawn, and most lie at
an end of the memory. The suite also builds it with a copy that overwrites bytes before it
reads them, and it has to notice that.

Those of [data.txt](data.txt) read the [start data](../../../../coda/graph/data.md) of
[data](modules/data.coda), [scattered](modules/scattered.coda) and
[byte_sum](modules/byte_sum.coda) and go all of these ways, too. The suite also gives
the interpreter the longest segment that it can keep and one with a byte more. The
programs for [Linux](../linux/README.md) and [macOS](../machine/README.md) have start
data as well, and the one for a [board](../board/README.md) is refused.

The interpreter also runs three modules from [limits.lyr](limits.lyr). Each has
four blocks. With `Q4992` the code takes two bytes of the first block row.
With `Q44987` just four whole rows remain. With `Q44988` there are only
three, so the answer is `inconclusive room`. The other two return.

With `S1248` and `S1249` the code takes 750,166 bytes. Each of 436 distinct
states needs four bytes and 128 grants of 24 bytes each. Their records start at
1,153,072. The segment bytes start at 1,151,824, behind two header words and
one address and length. The first module reads the last byte that fits and
returns 7. The second needs one byte more and gives `inconclusive room`.

Those of [floats.txt](floats.txt) compute with [floats](../../../../coda/graph/floats.md). They
go the ways of flat.txt, also after the passes. The engine sets the sign of each NaN that it
makes, as the standard permits, and the suite builds a compiler that keeps that NaN and has
to notice it. The results come from the same exact arithmetic
as those of floats.json below. Requests and answers give a float as its bits. `not_fused`
rounds a product to the number that the sum behind it takes away, so a fused operation would
leave a rest there. In `ruled` another order of the sums rounds elsewhere. The tables of
refusals for the compilers, for `narrow`, for a [board](../board/README.md) and for the
processors of [Linux](../linux/README.md) that know no floats have a line for a type and
one for an operation.

Those of [references.txt](references.txt) call through
[references](../../../../coda/graph/references.md) and go the ways of floats.txt. The answers
were worked out by hand, and `ref_identity_fuel` and `ref_identity_less_fuel` show what such a
call costs. `ref_tail_in_table` makes more tail calls than the engine has frames. The suite
also builds a compiler that makes ordinary calls of them, and the engine has to run out of
frames. The tables of refusals for `narrow` and the lowerers have a line for a type and one for
an operation here, too.

Those of [atomics.txt](atomics.txt) run the
[atomic forms](../../../../coda/graph/atomics.md) and go the ways of flat.txt. The numbers
come from a program in Python that keeps the memory as bytes. A run has one thread, so no
line shows a weak outcome. [atomics.lyr](atomics.lyr) holds each write to the rule for the
single byte as flat.lyr does, also behind a trap at an address that is no multiple of the
width.

The lines of [threads.txt](threads.txt) start [threads](../../../../coda/graph/threads.md). They go
the way of sends.txt, also after the passes, and run [on a
Mac](../../darwin/README.md#programs-with-threads) as programs. The answers were worked out by hand
from the rules of the page. The module gets 16 pages once and then one more than the interpreter has
for it. [races.lyr](races.lyr) draws 6,000 rounds of up to 60 accesses, fences, starts and joins. It
keeps all of them and builds the table of what happens before what from the definition. The
interpreter's code has to find the first race of each round at the same byte, and no other. The
suite builds it with three mistakes, a relaxed load that acquires, a relaxed store that releases and
a store that hands on what the one before it released, and has to notice each.

[Suite 51](runs.lyr) also gives the engine all five narrow `cmpxchg` instructions
directly. Each starts with four bytes of `ff` and tries to write zero. An expected
word of -1 matches at the access width and -2 misses. The answers check both the
zero-extended old word and all four bytes after the exchange. A separate compiler
mutation removes the mask only from the success test for a byte. The exchange still
writes the byte, but the flag changes from 1 to 0.

[atomic_cases.txt](atomic_cases.txt) has the form of cases.txt and goes through every
order and every pair of them. The tables of refusals have lines for these forms as well.

Those of [vectors.txt](vectors.txt) compute with
[vectors](../../../../coda/graph/vectors.md), each operation in each shape that it has:
the [arithmetic](modules/vectors.coda), what gives or takes a [mask](modules/vector_masks.coda)
and what works on [single lanes](modules/vector_lanes.coda). The modules and the results
come from a program in Python that computes lane by lane with integers and with `struct`
for the floats. They run in the interpreter, before and after the passes. The engine does
not know the instructions, so the last module and [vector_rows](modules/vector_rows.coda)
have an export `every_row` that compares these results itself, and
[lane_tests.lyr](../../../../.x/lane_tests.lyr) runs it in Wasmtime. The same goes for
[repaired_lanes](modules/repaired_lanes.coda).

Put new vector loops in [vector_loops.txt](vector_loops.txt). The interpreter,
the pass suite and Linux targets with vector registers read both tables
through [vector_runs](requests.lyr). Row numbers start over at each table.

The lines `abreast_*` and `across_*` run loops before and after they
[become vectors](../../../../coda/graph/vectors.md#loops-in-lanes). The old loops are here as well,
since data.txt also goes to processors that have no floats.

Those of [sifted.txt](sifted.txt) run the loops that `sift` has given vectors. They go the
ways of vectors.txt, and the answers are those of the loops before the pass.

In [lane_traps](modules/lane_traps.coda) the first round divides by zero in the
body or takes a remainder by zero in the header. Neither result has a user.
[passes.txt](passes.txt) requires `abreast` to keep both loops unchanged. For a
memory of 65,536 pages, [lane_tests.lyr](../../../../.x/lane_tests.lyr) runs
`clear(-4, 8, 1)` in Wasmtime before and after the pass. The first store writes
the last word. The other seven replace the first seven words of the 640 bytes
that `clear` folds with multiplier 31, giving 2021960035.

Those of [features.txt](features.txt) call functions that
[need a feature](../../../../coda/graph/features.md). A request with `+x86_64.avx2` takes the
way for a processor that has it. The other ones go the ways of floats.txt too, since no engine
has a feature.

The lines `repair_*` of floats.txt show where a [NaN](../../../../coda/graph/vectors.md#one-nan)
is put right. The module [repairs](modules/repairs.coda) sends the NaN of an operation and one
with other bits to each kind of use, through blocks, a loop and a swap. The engine sets the
sign of each NaN that it makes, so a missing repair changes the answer.

The interpreter cannot call an [import](../../../../coda/graph/imports.md). The lines
`import_unresolved`, `import_uncalled` and `import_service` of runs.txt show that it says so before the module
writes anything. All lowerers have a line in their tables of refusals.

[host.txt](host.txt) has the runs with imports, in the form of [wasi.txt](wasi.txt). The
engine gives them the [module `host`](../../wasm/README.md#execution-in-the-reference-engine),
whose functions give an input back or call the export `back`. A `*` in front of an export
runs it twice in one instance, and the answer is that of the second run. The module
[library](modules/library.coda) holds the rules of an instance, [host](modules/host.coda) the
types of words, [host_floats](modules/host_floats.coda) those of floats and
[spans](modules/spans.coda) both sides of the end of a range. The engine has no
host that goes on after a trap of an export, so no line shows that the call around it ends.

[numbers.json](numbers.json) has 532 results of the operations. They come from Python,
whose integers have no width, and cover the smallest and the largest numbers, shifts by
the width and halves with a carry. [numbers.lyr](numbers.lyr) computes each row with the
code that the interpreter uses. Suite 3 starts it, and once more with one changed
result, a row that the program has to name.

[floats.json](floats.json) has 464 results of the arithmetic on
[binary32 and binary64](../../../../coda/graph/floats.lyr), and
[conversions.json](conversions.json) has 336 between those and words. The
results come from a program in Python that computes with integers and
fractions only, so no float of a processor has a part in them. They cover ties, the
subnormal numbers, both ends of each exponent, signed zeros, NaNs with other bits, and the
last number on each side that a word can hold. [floats.lyr](floats.lyr) computes each row,
and suite 3 starts it as it does for the numbers.

An answer that is a result or a trap also has to come from WebAssembly. The suite
compiles the module and runs it in the [engine of the Wasm
suite](../../wasm/README.md#execution-in-the-reference-engine), which shares no code
with Coda. A line may have a fifth part for what this way answers instead:

| Fifth part | Meaning |
| --- | --- |
| `limit` | The run is too long, too deep or asks for more memory than the engine allows |
| `trap` | Exhaustion of the default budget stops with `unreachable` in WebAssembly |
| `unsupported ...` | The compiler prints this line |

[rows.lyr](rows.lyr) turns the table of numbers into a module, with
[rows.txt](rows.txt) as its form. Its function `main` computes every row and
compares the results itself. So the interpreter and the compiled code are
held to the results of Python too. The module `numbers` has the table, and
`wrong` has the table with one wrong result, which `main` has to name.

The suite also builds a compiler that writes an addition for each subtraction, to show that the engine notices it. Another one lets [two values share a local](../../../../coda/graph/webassembly.md#values-with-one-local) where an instruction reads one behind the place of the other, and a third takes every value for one that is [0 or 1](../../../../coda/graph/webassembly.md#shorter-instructions).

The lines of [brief.txt](brief.txt), `placed_*` of data.txt, `pooled_*` of floats.txt and `awaited_*` of atomics.txt show what makes a module for WebAssembly short, both in the code of the module itself and behind the passes. The makers of their answers are formulas in Python and an interpreter of its own.

In [brief](modules/brief.coda), `operands` takes both differences from
one call. It zero extends the first and sign extends the second. For
9 and 4 the high half of `5 × (2^64 − 5)` is 4. The function uses that
word twice, multiplies the sum by 64 and adds the first difference,
giving 517. Reversing the inputs makes the high half zero. For
2,147,483,647 and −1 both differences wrap to the same 32 bits.
The [use counts](../../../../coda/graph/webassembly.md#where-a-value-waits)
must include both operands even when they name the same value.

[The length check](literal_lengths.lyr) compares the
[predicted byte count](../../../../coda/graph/wire.md#constants-in-webassembly)
with the end of the actual encoding. For each power of two through
`2^63` it tries that value, its predecessor and their bitwise complements
as both an `i64` and a low word. It also tries both floats and a vector.

The same results are possible without [sharing a constant across
functions](../../../../coda/graph/webassembly.md#one-place-for-many-functions).
So [suite 51](runs.lyr) also checks the immutable globals for the `i64`
and `f32` in [pooled](modules/pooled.coda) and the vector with lanes
0, 1, 2 and 3 in [packed_lanes](modules/packed_lanes.coda).
The five-byte literal `0.7:f32` has four copies across three functions.
Replacing the first operand of the sum in `halved_plus` by another
`0.7:f32` gives it a local there. Only three copies remain, so a global
would save one byte and the writer omits it.

[wasi.txt](wasi.txt) tests [wasi_main.lyr](../../../../coda/graph/wasi_main.lyr)
(`//coda/graph:compile_wasi`) in the same engine: standalone WASI Preview 1 modules
with `read`, `write`, `send`, `stop`, `memory` (including out-of-bounds traps at its end
`M * 65536`), `room`, `spend`, loops and preserved exports, as well as refusals for missing or
ill-typed `main`, for `"memory"` export collisions and for a memory that leaves no page for
the arguments of the process. The lines `wasi_host` call `fd_write` and `proc_exit` as imports
of the module. The lines `wasi_send` send bytes from the end of the memory, from the bytes
that the call borrows itself, and from places behind the end, where a sum of 32 bits would
wrap. The engine has only the stream 1 and ends a run at `proc_exit` whatever the status is.
Wasmtime has the rest in the [checks of the full dialect](../../../../.x/command_tests.lyr).

## Covered bytes

In [covered_bytes](modules/covered_bytes.coda), a successful check of
`4*x < 65536` implies that the last possible address of the first byte
is 65532. Checking `4*x + 3` also covers the four bytes. Checking
`4*x + 4` can let the sum wrap to zero when the first byte is at
0xfffffffc. The [gather pass](../../../../coda/graph/gather.lyr) uses
the [same implication](../../../../coda/graph/affine_gaps.lyr) as
the pass that removes [checks](../../../../coda/graph/checks.md#scaled-fields).
The check still has to dominate the access.

For `triple`, the checked word `6*x` can be any even number below
21846. Tripling the largest, 21844, leaves room for four bytes. In
`further`, the limit admits 21846 as well, so the first store can
already trap. In `half`, changing x by 2^30 leaves `4*x` unchanged
but can move `2*x` by half a word's range.

In `read` the four loads can go even across a charge. In `before`
the first can trap before that charge. With only one unit left, the
run must trap on input -1 and exhaust its budget on input zero. See
the [result](modules/covered_bytes_less.coda), [calls](data.txt),
[edits](remaining.txt) and [instruction counts](steps.txt).

## Tagged products

In [tagged_products](modules/tagged_products.coda) the two factors of
`odd` are `4*(x | 0x40000000) + 1` and `4*x + 3`. The tag vanishes
when multiplied by four. The product is `16*x*(x+1) + 3` modulo 2^32.
One of x and x+1 is even, so the low five bits give 3. The sixth
bit differs at zero and one in `more`. In `joined` both inputs give
2 modulo four and those six bits give 35.

[Align](../../../../coda/graph/affine.lyr) the forms before looking up
the [fixed bits](../../../../coda/graph/bounds.md#products-of-affine-forms)
of the common base. In `pair` both bases need projection. In `low`
the mask also clears the bottom bit, and in `distinct` the two inputs
are independent. Either change lets the product end in 4. In `divide`
the result is always zero on return but the division can still trap.
See the [result](modules/tagged_products_less.coda), [calls](arithmetic.txt),
[edits](remaining.txt) and [instruction counts](steps.txt).
