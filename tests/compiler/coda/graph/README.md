# Verifying, running, compiling and optimizing Coda graphs

Each module of these tables is a [text of Wire v2](../../../../coda/graph/asm.md), such
as [scattered](modules/scattered.coda). [modules.lyr](modules.lyr) assembles it once per
suite. Three of them stand among the [examples](../../../../coda/examples/README.md):
`sum`, `poly` and `save`. [Suite 86](../wire/README.md#the-way-back) holds every text to
what `coda_dis` prints, so a new module needs no line there. Write it by hand, assemble
it, and keep the text that `coda_dis` gives back.

Some modules are too large for a file, so a program writes them. [limits.lyr](limits.lyr)
and those that share [lines.lyr](lines.lyr) with it write large ones, and those of
[generated.md](generated.md) draw them. All of them print texts.

## Verifier cases

[Suite 3](verify.lyr) gives the [verifier](../../../../coda/graph/README.md)
one module for each line of [cases.txt](cases.txt) and compares the exact answer: silence
and status 0, or one line and status 1.

```text
NAME | MODULE | EDIT | ANSWER
```

MODULE is a file of [modules](modules/) without its extension, or `sum` for the
[example](../../../../coda/examples/sum.coda). EDIT is one of these:

| EDIT | Changes |
| --- | --- |
| `-` | Nothing |
| `OLD => NEW` | The first OLD of the text |
| `in @f: OLD => NEW` | The first OLD from the function `f` on |
| `cw OLD => NEW` | These bytes of the module, in hex. OLD has to stand there once, and NEW is as long |

`\n` stands for a line break. An OLD that is not there fails the suite. ANSWER is `valid`
or the whole refusal, and it says who refuses:

- **`G`, `D` and other codes** come from the tool under test. An assembler without its check
  writes the wrong module. It takes the number of names in front of a call through a
  [reference](../../../../coda/graph/references.md) for the results, since only the check
  finds the signature. A mistake that no text can hold is an edit of bytes. An operand
  that counts back to in front of the first value, as `7d` does, names no value.
- **`T` and `unsupported`** come from that assembler, which writes no module then. A text can
  only name a value above it, so a value that is not there yet is
  [`T8`](../../../../coda/graph/asm.md#answers) and not `G1`. A module that only is too much
  work gets as far as the tool, which then has to say `unsupported size`.

An unknown word can want the same slot in the
[table of words](../../../../coda/graph/asm_words.lyr) as a known one, as `wuae` does with
`wrap`. The search then goes on and finds nothing.

For the module `limit`, EDIT is a request to [limits.lyr](limits.lyr), which writes a
module of that size as a text. Each limit has a line for the largest module that fits and one for
the next larger one. A tool also refuses a module that could spend its budget, so rows
of a few thousand blocks have such lines too. For the module `turns`, EDIT is a number of
functions. Their loads take turns at many addresses,
and a pass that looks for each one among the last accesses spends its budget before it
has an answer. The assembler would spend its own on such a text, so
[turns.lyr](turns.lyr) writes the words of [builder.lyr](../wire/builder.lyr), which
makes the bytes. For the module `stretched`, [stretched.lyr](stretched.lyr) writes sums
and bytes far behind the start of a function, at both sides of the most that a pass
takes. It also writes a function with so many values that a pass with tables behind its
room would change what `dead` knows about other functions, and `~ TEXT` asks for a
module that still has TEXT. With an `e`, `fold` makes a function of that many cells
longer by two. The new code of `e65533` takes all the space that a function has. Up to
`e65529` the [copy](../../../../coda/graph/plain.lyr) asks for space once for the whole
row. With `h` or `v`, a full caller (`wholes`) hits its code or Wire v2 value limit.
[apart.lyr](apart.lyr) writes the module `apart`. With a `q` before the number, each function has 4,095
divisions on one branch and 4,096 remainders on the other. All divisions, including one
in the entry block, have the same hash. The first lookup must discard the whole sibling
branch once and keep the entry quotient for the last lookup. With an `i` the number
counts block inputs after the entry. Each receives the preceding value or the original
one, and a loop may give it back to itself. A scan of the whole function per change runs
out of steps at 3,200. With a `j` the number counts functions. All 3,000 inputs in each
chain also feed a final block. Its list starts with 1,024 copies of the original value.
Checking those copies on every visit runs out of steps at `j8`. Keeping one copy lets
[the pass](../../../../coda/graph/inputs.lyr) drop all 3,001 inputs in each function.
With an `r` the last input changes first. Each preceding input then gets itself back on
one edge and its predecessor on the other. At `r4094` the entry and exit bring the
function to the limit of 4,096 blocks. Moving the uses of inputs that already have
replacements or following the chain again on every edge spends the budget. Only the
first block after the entry should gain a literal. With an `s` the number counts
functions of 63 blocks, the most that take the [quick dominator
search](../../../../coda/graph/flow.lyr). The first 62 blocks form a path to a switch.
Its 1,024 cases alternate between blocks 2 and 3 and the default also goes to 3. The two
targets need just two climbs of the path per search. In `s240` the verifier keeps the
blocks for `report fold`. Nothing folds, so all 4,354 cells of each function stay. With
an `n` that many functions hand on 128 inputs, each to the next one in three calls. All
of them are 7 in the end, which [given](../../../../coda/graph/given.lyr) finds as long
as its table has room for each input of a call: with `n171` and not with `n172`. The
second table has a row for each input and ends between `n256` and `n257`. With a `c`,
`f0` calls a function with one literal and that many charges. Up to 128 instructions of
this kind go where the call was. With an `l`, `f1` has that many literals and gets one
more from its only call. A pass has places for 7,900 numbers, and `given` needs one for
each input that it drops. Without places of its own the sum in `l7900` came out as
7,901. `f1` checks each of them, since Wire v2 has no literal that nobody takes. With a
`b`, `f0` calls three functions once each, of that many blocks, of 32 and of 3. With `b60` the function around the calls gets 96 blocks. With one more the largest
stays. With an `o`, so many functions have 10,000 charges each and call a small one of
their own. [move](../../../../coda/graph/tails.md#what-a-move-costs) writes 30 of them.
Behind `share` less of the request is left, and it writes 10. Behind ten other passes it
stops after 12 of 16 functions. With an `e`,
`f0` calls the last of so many functions three times and the one before it twice. `rank`
puts them in front in `e121`, but leaves `e120` alone. With an `h` the number counts calls of `f1`, each with
128 of 3,000 literals. All literals have one hash in the [table of
constants](../../../../coda/graph/locals.lyr). In `h100` a search without a bound spends
the steps of `compile`.

| Module | Shows |
| --- | --- |
| [joins](modules/joins.coda) | Two branches that meet, and a block that nothing reaches |
| [late_parents](modules/late_parents.coda) | A chain of blocks with one in between that nothing reaches |
| [cycle_flags](modules/cycle_flags.coda) | Loops with and without a call, and one that nothing reaches. Each function has [other flags](../wire/README.md#the-way-back) |
| [function_places](modules/function_places.coda) | After an import the first function [calls the third then the second](../wire/README.md#the-way-back) |
| [literal_slots](modules/literal_slots.coda) | A function without results between the values of its caller |
| [crossing](modules/crossing.coda) | A branch that joins the other one halfway |
| [entries](modules/entries.coda) | A loop with two entries |
| [calls](modules/calls.coda) | Calls with several results, tail calls, both types and a switch |
| [across_words](modules/across_words.coda) | A wrap and a high product use [both inputs](../machine/README.md) after a call with two results |
| [moves](modules/moves.coda) | An edge that swaps two values, recursion, and division |
| [basics](modules/basics.coda) | One operation in each function, and a call |
| [late](modules/late.coda) | A function with 17 inputs behind the one that calls it |
| [passing](modules/passing.coda) | More inputs and results than aarch64 has registers for, in calls, tail calls and an export |
| [spread](modules/spread.coda) | One input and 17 results |
| [costly](modules/costly.coda) | Endless loops of transitions that take long |
| [names](modules/names.coda) | Two names with the same place in the table of names |
| [literals](modules/literals.coda) | The numbers on both sides of each length that WebAssembly has for a literal |
| [longer](modules/longer.coda) | Words of 32 bits in operations on 64, where `extend_u` stands between. Includes literals on both sides of 0, results of operations, a sign, a loop, two arms, more words than registers and two i64 arguments that trade places at a tail call. `checks_halves` traps if a move loses the upper half of a word |
| [products](modules/products.coda) | The upper half of a product of 64 bits: beside the lower one, with a literal on either side, of a number with itself, with more values than registers and of what a call gives |
| [scaled](modules/scaled.coda) | Sums with a multiple of 2, 4 or 8, as a product or a shift, on either side and of both widths, up to the bits that go over the end. Beside them stand sums with other factors, a count of the whole width, a multiple that something else reads or that another block has, and a shift of 32 bits in a sum of 64 |
| [cleared](modules/cleared.coda) | The lower half of a word of 64 bits after a shift to the right by 31, 32 and more bits, by a count that only the run knows and with the sign, also where the shifted word is needed again |
| [constants](modules/constants.coda) | Constants with many uses: from one literal and from several, two that differ only in their upper halves, an `f32` with the bits of an `i32`, a NaN, some in a loop and one that nothing takes. A float in front of a loop also has the bits of a word in it, for both widths |
| [memory](modules/memory.coda) | Loads and stores on both sides of the end of the memory |
| [effects](modules/effects.coda) | Input, output, units and nested calls |
| [room](modules/room.coda) | What is left of the room for frames |
| [shared_room](modules/shared_room.coda) | A tail call and a direct call carry the [remaining room](../../../../coda/graph/webassembly.md#room) through two functions that never read it. The leaf needs 16 of the 80, 16 or 15 bytes left by the caller |
| [sends](modules/sends.coda) | Bytes for a stream from each end of the memory, behind waiting output and in the middle of units, and a run that ends with a status |
| [flat](modules/flat.coda) | Accesses of two and eight bytes, `copy` and `fill` at each end of the memory, over each other and between other actions |
| [data](modules/data.coda) | Start data at both ends of the memory, two segments that touch, and the zeros around them |
| [scattered](modules/scattered.coda) | Segments a few bytes apart, on both sides of the distance at which [programs](../../../../coda/system/README.md#start-data) copy them apart, over the end of a page and at the end of the memory |
| [unread](modules/unread.coda) | Start data in a module without a load |
| [ranges](modules/ranges.coda) | `copy` and `fill` of words and single bytes, up, down and at both ends of the memory, with all registers in use, and the wide accesses with values in registers, in slots and as literals |
| [imports](modules/imports.coda) | An import of each origin, with each type at the boundary |
| [floats](modules/floats.coda) | Each [operation on floats](../../../../coda/graph/floats.md) with each type. The bits of a NaN through memory, an edge and a call, a sum over a loop, and endless loops of the operations that take long |
| [float_branches](modules/float_branches.coda) | A switch or check alone reads a float comparison, or a second use needs its result as a word. Signed zeros, infinities and NaNs test both ways of the branch |
| [numerals](modules/numerals.coda) | Literals of floats and large words on either side of an operation and a comparison, around a loop and as an answer, numbers that agree in one half, and more of them than [x86-64](../../../../coda/arch/x64/README.md#large-literals) keeps for a function |
| [twice](modules/twice.coda), [twice_less](modules/twice_less.coda) | Doubling a float with 2 on either side, with its bits in a word and with the next larger number or a negative factor that must stay |
| [short_floats](modules/short_floats.coda) | In a loop with a call, 32 short floats must leave room for a word that can move. In one without a call, the `f64` limit and step have the same low half |
| [scalars](modules/scalars.coda) | Floats at the boundary of an export for C, beside words, without an action |
| [weighed](modules/weighed.coda) | More words than there are registers. A loop reads two of them in each turn, and four blocks behind it read each of the others once |
| [weights_reset](modules/weights_reset.coda) | Two functions keep eight words across a call. A different word is returned twice in each function. |
| [exit_weight](modules/exit_weight.coda) | One word more than AArch64 has registers for. An early-return exit between the loop header and its back-edge reads one word four times, while the loop body reads the rest twice; only the exit-only word goes to a slot |
| [retested](modules/retested.coda), [retested_floats](modules/retested_floats.coda) | Loops where a lowerer may [repeat the test](../../../../coda/machine/README.md) on a way back. They test a word or a float, take two ways back, swap values, make eight or nine moves or repair nine NaNs on exit. A square made at each turn must stay in place |
| [lightest](modules/lightest.coda) | One word more than AArch64 has registers for, which has fewer uses than each of the others. So it is the one that goes to a slot |
| [restored](modules/restored.coda) | One to seven values that live across a call which can trap, and a recursion that keeps one |
| [bits_carried](modules/bits_carried.coda), [bits_words](modules/bits_words.coda) | [Words that hold floats](../../../../coda/machine/README.md#words-that-are-bits-of-floats) at the ends of memory, in slots, on edges that swap them and with a NaN repaired after a loop. In `later` a word must survive a [call in a different block](../linux/README.md#mistakes) |
| [untouched](modules/untouched.coda) | Floats that are only moved: over a call, around a loop and from a literal |
| [made](modules/made.coda) | Floats that no list of types and no literal names |
| [packed_lanes](modules/packed_lanes.coda) | More vectors than there are registers, in slots, over a call and around a loop where each changes its place, and the one NaN in a lane. A digit for each lane says what it is, or 1 where it has the bits that it should |
| [repaired_lanes](modules/repaired_lanes.coda) | Vectors whose NaN is [put right](../../../../coda/graph/vectors.md#one-nan) by one test in WebAssembly: several of both shapes, more than can wait, one whose local gets a value from the memory before that, and one that both ways of a switch store |
| [vectors_carried](modules/vectors_carried.coda) | A vector that is only loaded and stored, so nothing else says that the module has [fewer pages](../../../../coda/graph/vectors.md#in-the-interpreter) |
| [twos](modules/twos.coda) | Operations on vectors in twos, which [AVX2](../../../../coda/arch/x64/README.md#avx2) can do at once: with the operands in one register, in halves of two, turned or shared, more pairs than there are registers, over a call and around a loop, loads and stores side by side and with a gap, and sums with factors |
| [features](modules/features.coda) | Functions that [need a feature](../../../../coda/graph/features.md) behind each kind of guard |
| [rounded](modules/rounded.coda) | Rounding, subnormal numbers and each source of a NaN, checked by the module itself, conversions to words at their ends, and a conversion right where the units end |
| [system](modules/system.coda) | System calls of Linux with each type at the boundary, ranges at the end of the memory, and calls between other actions |
| [process](modules/process.coda) | The [services of the process](../../../../coda/graph/imports.md#services-of-the-process), and a function that calls one in a second process with the same memory |
| [workers](modules/workers.coda) | [Workers](../../../../coda/arch/x64/README.md#workers) with each kind of end, their copy of the memory and the memory that they share, as [programs for Linux](../linux/README.md) |
| [worker_pages](modules/worker_pages.coda) | Workers with a copy of a larger memory, most of which nobody has touched |
| [callbacks](modules/callbacks.coda) | A system call with the reach `"all"`, without a `room` |
| [system_far](modules/system_far.coda), [system_half](modules/system_half.coda) | Ranges of system calls in memories that end at 2^32 and at 2^31, with lengths and factors on both sides of 2^31 |
| [references](modules/references.coda) | [References](../../../../coda/graph/references.md) over an edge, as an input and as a result, to a function that takes one, in tail calls that need one frame, and to functions that write, store and trap |
| [referred](modules/referred.coda) | References in front of each pass, see [below](#passes) |
| [atomics](modules/atomics.coda) | Each [atomic form](../../../../coda/graph/atomics.md) with each width, a lock and a fence |
| [atomic_each](modules/atomic_each.coda) | Each operation of a read-modify-write and a compare-and-swap with each width, one value as every input, and more values around them than registers |
| [fullest](modules/fullest.coda) | The last bytes of the largest memory that the interpreter keeps |
| [ordered](modules/ordered.coda) | Atomic forms and fences in front of each pass, see [below](#passes) |
| [threads](modules/threads.coda), [thread_orders](modules/thread_orders.coda), [crews](modules/crews.coda) | [Threads](../../../../coda/graph/threads.md) with each way to use a handle, the orders that hand on a word, each kind of race, the room, the streams and the ends of a run. The last one has inputs of each type with and without a register, recursion in a thread, more threads than a tool can have at a time, streams that several threads use, a float and a vector over a `join`, and ends while others wait or run |
| [pointed](modules/pointed.coda) | A reference that no list of types names |
| [through](modules/through.coda) | A reference that is used twice, over a call and in blocks below its own |
| [indirect](modules/indirect.coda) | Calls through references right where the units or the room end, with inputs in other places and on the stack, and cycles of them whose charges show no bound |
| [contended](modules/contended.coda) | Two processes that change the same words with [atomic forms](../../../../coda/graph/atomics.md), as [programs for Linux](../linux/README.md) |
| [together](modules/together.coda) | The same with functions of C, as a [program on a Mac](../../../../lyren/build/tests/README.md) |
| [called](modules/called.coda) | The same kinds of calls as a [program of this machine](../../../../lyren/build/tests/README.md) |
| [most](modules/most.coda) | A memory of 1 GiB and its last bytes |
| [top](modules/top.coda) | The largest memory, which ends at 2^32: accesses, `copy` and `fill` at its end, at literals around 2^31, with more values than registers and at sums with literals behind 2^31 |
| [distant](modules/distant.coda) | Accesses at sums with literals behind comparisons that say enough for a [distance](../../../../coda/arch/x64/README.md#distances) and behind some that do not, over both ends of an i32, with sums that something else needs, and with more distances than one place of the table |
| [reached](modules/reached.coda) | Accesses at an address and a literal behind an access at that address, which [shows that it is one](../../../../coda/arch/x64/README.md#distances): in the same block, below it, around a loop, and on one of two ways only |
| [rounds](modules/rounds.coda) | Loops whose counter goes below zero while an access takes it. A test on one way back stands beside a way without it, only skips a block, meets the other answer again, looks at another value than the one that goes round, or compares with a limit that changes. In `leaves` the test bounds every turn, and `wraps` and `fits` stand on the two sides of 2^32 |
| [made_once](modules/made_once.coda) | Literals that a processor may make once for several uses: in one block, for a word of 64 bits, in two arms where neither dominates the other, in a function whose only call stands in front of a `trap`, and in one with a call where the uses pay for a saved register |
| [loop_literals](modules/loop_literals.coda) | Literals that a processor may make in front of the loops that use them: one and several in a loop, more than it shares in two loops, one inside of the other, equal ones in front of and behind a loop, a switch on a comparison in block 0, a word of 64 bits beside one of 32 and a function with a call |
| [loop_literals_checked](modules/loop_literals_checked.coda) | The same in a loop with accesses that need no check, which stand behind where the literals were |
| [wide_literals](modules/wide_literals.coda) | Literals of 64 bits that a processor may keep behind the function: one for two arms, numbers that share one of their halves, the same number in a loop without a call and in one with a call, and more numbers than the lowerer has rows for |
| [loops_beside_calls](modules/loops_beside_calls.coda) | Literals of words and floats in loops without a call, in functions that call something in front of them, around them, on one of two ways to them or behind them, and words in loops with a call in each turn, one of them from a loop inside |
| [inside](modules/inside.coda), [reckoned](modules/reckoned.coda) | Accesses right at the end of the memory behind a comparison, behind an access of another width, below one, and in a block that both answers of a comparison lead to, for a target that [leaves out checks](../../../../coda/machine/README.md#accesses-that-are-inside). In `reckoned` the address is only known by its parts: a base below what is left of the memory, the same with a multiple, the same with a literal behind it, sums and products that wrap, a value that is not greater than another one, and inputs of loops. Each has a neighbour for which the parts say too little |
| [compared](modules/compared.coda), [compared_floats](modules/compared_floats.coda), [compared_vectors](modules/compared_vectors.coda) | Switches on a comparison with literals behind it, for a lowerer that [moves the comparison](../../../../coda/machine/README.md#where-values-live) up to the switch: literals of both widths, the comparison read on an edge and behind the switch, literals read in a later block, two such blocks and a loop, a comparison of floats, which stays, and literals of vectors |
| [covered](modules/covered.coda) | Checks in front of accesses that [fault at the same places](../../../../coda/arch/x64/README.md#checks-that-an-access-makes), and beside them some with a limit one too small, in front of an access somewhere else, in one way only, or with an output or a call between |
| [kept_free](modules/kept_free.coda), [kept_counting](modules/kept_counting.coda) | Five values live over a call, once negative ones with a trap behind it. Only the second module counts units, so x86-64 has [one register less](../../../../coda/arch/x64/README.md#registers) for them |
| [switch_bounds](modules/switch_bounds.coda) | A switch reads a block input. Another reads the first result of the last block, with exactly one independent sum behind it. [Suite 55](../machine/README.md#wrong-lowerers) checks that the comparison moves past that sum. |
| [bounded](modules/bounded.coda) | Addresses whose parts have limits from a byte, half a word, a remainder, a mask, a shift, a product or a comparison with a masked value. A large product, a sum of two loose bounds or an unknown operand can let an address wrap to 0 |
| [stacked](modules/stacked.coda), [stacked_floats](modules/stacked_floats.coda) | Values that can wait on the [stack of WebAssembly](../../../../coda/graph/webassembly.md): a load in front of a store and of a `write`, an address that is read again behind the value for it, an edge whose last value writes to a local, an i64 whose halves cancel, and floats that never were words |
| [lengths](modules/lengths.coda) | A `copy` of each length up to 136 bytes by a distance, up or down, and a number for the words at both ends and in the middle of each |
| [brief](modules/brief.coda) | [Short forms](../../../../coda/graph/webassembly.md#shorter-instructions) for rounding, literals, branch tables, bits and shared locals. With input 2, `carried` sends 7 through a loop and `backwards` sends it to two earlier blocks in turn. Both must return 19. Stopping after two sweeps gives 11 |
| [result_bits](modules/result_bits.coda) | A tail call forwards eight results. Either the first or the last can be 7. Both switches must test for 1 even when the call takes a recursive turn. Mistaking 7 for 1 gives 11 in place of 12 or 21 |
| [placed](modules/placed.coda), [items](modules/items.coda), [nearby](modules/nearby.coda) | [Texts](../../../../coda/graph/webassembly.md#texts) of each length and [arrays at the end of the memory](../../../../coda/graph/webassembly.md#checks-that-the-engine-makes), up to the first index behind them |
| [pooled](modules/pooled.coda), [awaited](modules/awaited.coda) | Literals of each type in many functions beside a room that is an input, and atomic forms with values that wait below them |
| [distances](modules/distances.coda), [shifted](modules/shifted.coda) | One `copy` of up to 3,001 bytes, up or down by 1 to 3,001 bytes, and a number for all words of the memory after it. A target may do long copies in another way than short ones, and those by a few bytes in a third one. The second one starts at 16 places side by side, since a target may first go to an address that it can write to at once |
| [top_long](modules/top_long.coda) | A word of 64 bits in the largest memory |
| [top_data](modules/top_data.coda), [top_send](modules/top_send.coda) | Start data on both sides of 2^31 and up to the last byte of the largest memory, and that byte for a stream |
| [shown](modules/shown.coda) | Exports, imports, start data, references and functions that only a part of the exports needs, for [components](../component/README.md#what-stays) |
| [shown_sums](modules/shown_sums.coda), [shown_peek](modules/shown_peek.coda), [shown_chosen](modules/shown_chosen.coda), [shown_step](modules/shown_step.coda) | What some of these exports need of it, reduced by hand |
| [texts](modules/texts.coda) | Exports with strings and what a host calls around them, for [components](../component/README.md#what-stays) |
| [texts_echo](modules/texts_echo.coda), [texts_title](modules/texts_title.coda), [texts_count](modules/texts_count.coda) | What some of these exports need of it, reduced by hand |
| [frames](modules/frames.coda) | Functions that give back all room that they take, over branches, loops and calls |
| [frames_chain](modules/frames_chain.coda) | A loop inside of another one that calls behind it. The inner one gives back what it takes, so its charges [wait](../../../../coda/graph/frames.md), although the two ways into the outer one owe different amounts |
| [unlike](modules/unlike.coda), [tilted](modules/tilted.coda) | A function that takes 65,535 bytes of room on one way and fewer on the other, and one with 300 and 100 bytes |
| [nested](modules/nested.coda) | Two calls that fill the room, tail calls in a circle, and cycles of calls whose charges show no bound |
| [wide](modules/wide.coda) | More calls than a stack of 8 MiB holds, and all of them have room |
| [charges](modules/charges.coda) | Units and room in each size that an instruction of aarch64 can hold, and those that it cannot |
| [places](modules/places.coda) | Addresses that are literals, checks behind a comparison, and a routine for a byte with all registers in use |
| [spent](modules/spent.coda), [pages](modules/pages.coda) | All units of a program, with no memory and with 17 pages |
| [streaks](modules/streaks.coda) | Several bytes of the input or the output in a row, as words, as halves, in the wrong order, where the word is gone and others with one value take its register, and where units, room or bytes end in between |
| [deep](modules/deep.coda), [long](modules/long.coda) | Many open calls, and more output than a buffer holds |

A refusal tells little unless the same module without the fault is valid, so each module
has a line of its own with `-`. To see whether the suite notices a wrong rule, change
one in [check.lyr](../../../../coda/graph/check.lyr) or
[flow.lyr](../../../../coda/graph/flow.lyr) and run it again. A line has to fail.

[paths.lyr](paths.lyr) holds the dominators to their definition. It makes 300 random
graphs of up to 31 blocks, many of them with loops that have several entries. For each
pair of blocks it looks for a way from the entry to the one without the other. It shares
no code with [dominators.lyr](../../../../coda/graph/dominators.lyr) and the quick
search in [flow.lyr](../../../../coda/graph/flow.lyr), and holds both to it. It also
checks the exact order of a fork with a shared successor and an unreachable block.
For a single block the entry must replace a stale sequence item, have order
and weight one and name itself as parent.
Reversing two edges puts the shared successor inside or outside another subtree in
postorder. Both searches must put the subtree back together and give the same order in
either case. In `two_entries` the walk sees the back edge from 3 to 2 before the edge
from 0 to 3. The quick search has to use the latter first to see that 1 does not
dominate 2. In `crowded` the only way out of the entry leads to block 1. Every other
block has a switch with 496 cases and a default. All 61 children of 1 must have weight
one. The word behind the 32 KiB of visits must survive all 30,814 switch edges. The
general search can use the depth-first tree if every edge it follows starts in the
subtree of its target's parent. One graph sends control to a finished sibling while that
parent is still open. Two more reach the limit of 4,096 blocks. The entry leads to block
1 of a cycle through 4,095 blocks. An extra edge from the entry straight to block 4,095
changes its immediate dominator from 4,094 to 0 and reduces the subtree of block 1 by
one. The walk sees this edge last. Repeated edges contribute the same predecessor. The
verifier still checks each argument. In [same_target_unseen](cases.txt) the second case
supplies a value from a sibling block and must give G1.

[compile.txt](compile.txt) has the same form for the
[compiler](../../../../coda/graph/README.md#compile-a-module). It also refuses what the
verifier refuses, and says so before it says that a module is unsupported.
The 4,096 functions of `functions_most` fill every row used first for a
function address and then for a body size. The next name exceeds the limit.
In [wasi_late_ref](wasi.txt), only the last function takes a reference to
the first one. The call through that reference writes the final `B`.

## Operand places

[operand_places.lyr](operand_places.lyr) checks every low byte at both type parities.
[Lists](../../../../coda/graph/code.lyr) at offsets 2, 4 and 6 end at 6, 12 and 16.
With 3 at offset 4 a jump has one edge and a switch has four. A jump's
last edge ends at offset 12. The same table checks the first edge and count
for owned memory and trees, including calls with one or two outcomes.
A shuffle skips 16 bytes. The [lowerer](../../../../coda/machine/operands.lyr) passes
literals, stops at endings and reads the reference of `call_ref` and `tail_ref` at
offset 2. Both calls still read it when their list at offset 8 is empty.
The empty range after an owned `free` starts at 8 too and has no reference.
Only `call`, `call_ref`, `spawn` and `join` give the search their number.

The [witness](../../../../coda/machine/README.md#witness) handles the operations
in `words.is_plain` together. Compare this set with the literal, unary and
binary word forms, including `mul_high_u`. Each defines one value and none
can join another instruction in a vector pair. The fixed length has to
agree with the general walk. Except for a literal the operands start at 2.

## Runs

[Runs](runs.md) describes [runs.txt](runs.txt), [arithmetic.txt](arithmetic.txt)
and the other tables that state what a module answers.

## Passes

[scaled.txt](scaled.txt), see [scaled.lyr](scaled.lyr), is shared with [suite 66](../../requests/README.md). Each row
gives a name, divisor, threshold, proposed product modulo 2^32 and decision for the
unsigned comparison `x / n < k`. Suite 52 requires the exact output of `fold dead`. Only
`apply` may replace the division with `x < k * n`. Each module runs before and after at
0, 2, 13, 14 and the last three words. At 2 the unguarded proposal for every refused row
returns 0. The original traps for `zero` and returns 1 for `overflow`. See
[#3987](https://github.com/ubugeeei-prod/lyren/issues/3987).

[Suite 52](passes.lyr) asks the [optimizer](../../../../coda/graph/README.md#optimize-a-module)
to replay [passes](passes.txt), [bounds](bounds.txt), [remaining](remaining.txt)
and [forwarding](forwarding.txt). The scenario audit uses the [same reader](modules.lyr).
Each row is `NAME | MODULE | EDIT | REQUEST | ANSWER`, with MODULE and EDIT as in
cases.txt. For `stretched`, `d` gives the length of a chain whose blocks read values
of the first block. With `p`, a loop scales a sum near the value limit.

| ANSWER | The optimizer has to |
| --- | --- |
| `= MODULE` | Print the text of this module |
| `! LINE` | Print the line and end with status 1 |
| `~ TEXT` | Print a module that has this text |
| `LINE; LINE` | Print these lines, a report |
| `> LINE` | Print a report that ends with this line |
| `< LINE` | Start the next request with this line and the opening brace of the module |

For the module `window`, [windows.lyr](windows.lyr) gives the edit to a generator, and
[windows.md](windows.md) says what the edits show.

| Module | Shows |
| --- | --- |
| [targets](modules/targets.coda) | Two calls to the same function, a reference, a thread and tail calls. Redirect the last new edge to an earlier target and exactly one function goes. The tail call in an unreachable block keeps its target until `dead` drops the block. |
| [byte_forward](forward.md) | When a stored word can replace a byte load |
| [divmod](modules/divmod.coda) | A quotient used in the same block and below it, a zero divisor, the least signed word, separate branches, mixed signs and a power of two |
| [triangle](modules/triangle.coda), [triangle_closed](modules/triangle_closed.coda) | Triangular numbers with an initial sum and unsigned wraparound. These functions need no memory, so the machine model and board can run them too |
| [byte_sum](modules/byte_sum.coda), [byte_sum_grouped](modules/byte_sum_grouped.coda) | A byte sum with a short suffix, unaligned loads and both sides of the memory limit. Only the cases in data.txt need the start data |
| [sought](modules/sought.coda), [sought_words](modules/sought_words.coda) | Loops that look for a byte: with one test and two limits, with three tests, with a byte that nobody knows and two ways into the loop, and with a switch over the byte. Beside them stand a loop with steps of two, one that goes on as long as it finds the byte, and one that asks for a byte from outside of the loop. The lines `sought_*` each break one condition, up to both sides of a number. The runs in data.txt have the byte at each end of a word, bytes behind it that a borrow makes look the same, limits less than a word away and the last word of the memory |
| [sought_arms](modules/sought_arms.coda) | Loops over bytes whose turns go one of two ways, by `lt_u` in both orders, by `eq` and by a switch, with writes, calls and a trap on the ways. Only the last one leads from the test to the next block itself, so `seek` may change no other |
| [sought_beside](modules/sought_beside.coda), [sifted](modules/sifted.coda), [sifted_lanes](modules/sifted_lanes.coda) | The first has a loop that looks for a byte while another [thread](../../../../coda/graph/threads.md) writes the second one behind it. Nothing races, and `seek` would read both in one word. The others have loops that look for a place, before and after `sift`: with two bytes and checks, without checks, with a frame and with two limits. Beside them stand loops that shift, write, have a frame behind the test or add the counter. The runs in sifted.txt have the place at each end of a vector, values that only fit in their low byte and the end of the memory. [sifted_crowded](modules/sifted_crowded.coda) has too many values for the pass |
| [fitting](modules/fitting.coda), [fitting_assured](modules/fitting_assured.coda), [fitting_placed](modules/fitting_placed.coda) | Loops that [ask in front](../../../../coda/graph/assured.md) whether their addresses are inside: with an item each turn, every second one, a literal number of turns, a first turn that comes from outside, a value that is read behind the loop, writes between the checks, an access behind a condition, and a number that bounds the index beside a value. Beside them stand a base that changes, a long loop with one check, a way out from the middle whose value is read behind the loop, a loop that compares nothing with its index and a comparison with a sign. The runs have a base that wraps to a valid address and one that ends right at the memory. In `fitting_placed` each block stands behind those that dominate it, which is their order in Wire v2. The module `crowded` has one more such loop, and [crowded.lyr](crowded.lyr) says what EDIT does to it |
| [fitting_nests](modules/fitting_nests.coda), [fitting_nests_assured](modules/fitting_nests_assured.coda) | Loops [with others inside](../../../../coda/graph/assured.md#loops-inside-of-the-loop) include pairs of five items, a test at the end, two loops side by side and two ways to give an index. Three levels get one copy. With four levels the inner three get one, even when the innermost reads an outer index. A check that stays can leave only the inner loop with a copy. A value read after an early exit from the innermost loop can rule out every copy |
| [counted_past](modules/counted_past.coda) | A guard in 64 bits asks for the first address and the rounds that a counter allows. Then the loop runs more rounds: the way of the counter at 0 stays in the loop, or joins the body, or the counter wraps and is below its limit again. So each access still has to be compared. In `left` the counter ends the loop, and the guard is enough |
| [wide_steps](modules/wide_steps.coda) | In `stride` and `down` a wide bound covers the offset and all the bytes of each access. In `word` it covers only the first byte. In `other` both arms reach the loop, and in `twice` the address goes up faster than the guard allows. In `after` the access is on the way out. In `high` the bound itself exceeds a word |
| [ahead](modules/ahead.coda), [ahead_twice](modules/ahead_twice.coda) | Loops that test their numbers against limits: two neighbours with a step that nobody knows, a loop that counts down by a comparison and one that does so by a switch, one with an early way out, and one with products and two limits. Beside them stand loops that need a value behind an early way out, have two jumps back, call a function, go down with their number, write in their first block or choose between two ways, and all of those stay. The runs in data.txt have too few rounds, the last number at its limit and one behind it, and sums that wrap |
| [abreast](modules/abreast.coda), [abreast_twice](modules/abreast_twice.coda) | Loops over numbers side by side: a product and a sum with a value of the caller, a square root and a quotient while a number counts down, words with a load behind a store, a copy to the place in front, and one value for all. Beside them stand a copy to the place behind, numbers that differ from round to round, two widths, and a step that is wider than the access, and all of those stay. Each adds up the memory at the end. In vectors.txt the two lists are apart, the same, or overlap by parts of a vector, the rounds are too few or no multiple of four, and some numbers are a NaN with bits of its own |
| [lane_limits](modules/lane_limits.coda) | Two loops that can just reach the minimum for lanes. Two overlap tests raise it to nine for the loop that counts up. The other counts down from at most 4294967295. Moving either limit in by one rules out the copy |
| [across](modules/across.coda), [across_twice](modules/across_twice.coda) | Loops around others whose rounds each make one number: weights over neighbours with a 0 in place of those behind the end and of a sum below 0, in both widths, and words that go back to their place. Beside them stand a round that reads what a later one writes, and a store in front of a switch, and all of those stay. In vectors.txt the ranges overlap, end in the middle of a vector, behind the memory or nowhere, and the rounds are too few |
| [lanes_next](modules/lanes_next.coda) | Two loops of each kind in one function, where the second one reads the counter of the first |
| [loop_moves](modules/loop_moves.coda), [loop_moves_less](modules/loop_moves_less.coda) | Two loops with checks, the second using the count and sum of the first. The last block leads back over the exit. A vector copy reads the second group of four after checking the addresses of the first. A gap of one word needs the scalar loop |
| [rules](modules/rules.coda), [rules_folded](modules/rules_folded.coda) | Each rule of `fold`, and beside them operations that have to stay |
| [bit_facts](modules/bit_facts.coda), [bit_facts_less](modules/bit_facts_less.coda) | The numbers 8 through 11 share a prefix, 7 and 8 differ in four bits. A mask or a sum that wraps can leave a multiple of four. The earlier division must still trap on zero. |
| [bit_edges](modules/bit_edges.coda) | The same block masks a word with −4 or −2. Only the first edge can skip the comparison with the rounded address. |
| [offsets](modules/offsets.coda), [offsets_less](modules/offsets_less.coda) | A sum still in use, offsets that cancel, two that differ only in the high half and two distinct reads. A division between writes can still trap after its result goes unused |
| [field_words](modules/field_words.coda), [field_words_less](modules/field_words_less.coda) | Two adjacent words at the end of a page and after wrapping. At byte offset 1 the store puts 1 in the second byte of the rounded word, so the load gives 256. A fence, atomic store, call or overlapping byte store keeps the load even when its address simplifies |
| [turned](modules/turned.coda), [turned_less](modules/turned_less.coda) | A switch on `x = 0` looks at x, a literal stands in front of a comparison, and the last byte of a word needs no 64 bits. Beside them stand tests that look the same and have to stay |
| [fused](modules/fused.coda), [fused_less](modules/fused_less.coda) | `fold`, `share`, `ranges` and `dead` each work on what the one before has found, also before anybody writes it: a sum that is a literal is shared with an equal one, a switch that `fold` or `ranges` decides leaves blocks out of reach, a remainder uses a quotient, a test on 64 bits becomes one on 32, a test of a sum looks at its number, a test for 0 turns a switch, and a check goes. The answer is the one of passes that each write the function |
| [swaps](modules/swaps.coda), [swaps_less](modules/swaps_less.coda) | `share` finds equal sums before and behind an atomic operation with two results |
| [chained](modules/chained.coda), [chained_less](modules/chained_less.coda) | The same for what the writer adds or leaves out: a literal in the place of an input is shared with an equal one, nothing is made for such an input, a division that becomes a shift does not keep its divisor, one that has a literal for its result does not stay for its trap, and a value that `share` has replaced gets no literal of its own |
| [no_feq](modules/no_feq.coda), [no_feq_ranges](modules/no_feq_ranges.coda) | An input that is a literal is no `feq`. The module has 563 bytes, which is also the cell of that operation, and the number is one that puts both into one list of `share`. A look at the start of the memory for the instruction of an input would find the length and take them for equal |
| [ones](modules/ones.coda), [ones_less](modules/ones_less.coda) | A switch on `t = 1`, `t <> 1` or `t xor 1` looks at t if that is a comparison. One with 2 stays, and so do those of a sum |
| [patterns](modules/patterns.coda) | Literals of `and`, `or` and `xor` that [aarch64](../../../../coda/arch/aarch64/README.md) can hold in an instruction: fields of 2 to 32 bits, a run that goes on at the other end, and words of 64 bits with equal halves. Beside them stand two that miss it by one bit, one with two runs and words with different halves |
| [quotients](modules/quotients.coda), [quotients_less](modules/quotients_less.coda) | Quotients and rests of divisors whose factor has 32 bits or one more, up to the largest word, and a quotient below a number. Beside that one stand tests that have to stay |
| [known](modules/known.coda), [known_used](modules/known_used.coda) | What `ranges` finds after a comparison, a mask, a test of a test, a case and a default. Beside each decision stands a test that looks like it and has to stay |
| [windows](modules/windows.coda), [windows_less](modules/windows_less.coda) | Tests of items behind `x < n - 3`. Those stay that are past the window, that have another limit or that no test keeps from wrapping |
| [between](modules/between.coda), [between_less](modules/between_less.coda) | Two comparisons in either order put a word between the index and its limit. The next item fits too. An earlier sum can wrap and two different words say nothing together. |
| [checked](modules/checked.coda), [checked_less](modules/checked_less.coda) | A check goes behind an equal or a stronger one, and decides a switch. One that only some ways to it have passed stays, and so does one that always fails |
| [actions](modules/actions.coda), [actions_kept](modules/actions_kept.coda) | A load that nobody reads stays, and so do two equal loads with a store between. A function with actions is written in the place of its call. A byte is below 256 |
| [gathered](modules/gathered.coda), [gathered_less](modules/gathered_less.coda), [ungathered](modules/ungathered.coda) | [Bytes that make a word](../../../../coda/graph/checks.md#bytes-that-make-a-word): words of 32 and 64 bits from bytes and halves, joined in any order, with and without checks, at the end of the memory, in a loop, behind a switch, around a `write` and charges. The functions of `ungathered` have to stay: a store in between, a byte that is missing, double or in another place, a wrong shift, a signed byte or half, a byte that is read again and two bases. The rows also give it the largest memory and, from [stretched.lyr](stretched.lyr), more checks than it remembers |
| [gathered_words](modules/gathered_words.coda), [gathered_words_less](modules/gathered_words_less.coda) | Two adjacent halves form a `load64`. A check covering just the first byte of the second half keeps that load before a `write`. A load with no check stays in front of one, and those behind it go. Other rows cover a full check, no check, a store in between, a gap and a half read twice |
| [worded](modules/worded.coda), [worded_less](modules/worded_less.coda), [halved](modules/halved.coda), [halved_less](modules/halved_less.coda) | [Words written byte by byte](../../../../coda/graph/checks.md#words-that-a-program-writes-byte-by-byte): with quotients, shifts and masks, at a literal address, with charges and checks between the bytes, two words side by side and one behind a lone byte. Beside them stand stores without a check or with one that leaves out the last byte, a load, a store or a call in between, two values, the highest byte first, a gap, three bytes, a mask of seven bits, a shift with a sign, a wrong shift and two blocks. The rows also give it the largest memory and more words than it remembers `halved` has the same for the halves of a word of 64 bits. They need no check, but a `spend` between them keeps them apart: with too few units the run must still trap at the first half and not end for want of units |
| [regrouped](modules/regrouped.coda), [regrouped_shared](modules/regrouped_shared.coda), [regrouped_again](modules/regrouped_again.coda) | [Sums of an inner sum](../../../../coda/graph/shorter.md#sums-of-an-inner-sum): bytes and items side by side with and without one at the start, a root that a block above has, three and four terms, products and shifts, differences, 64 bits, large and small numbers, sums that wrap, shift counts of the width and more and equal shapes in both widths. Beside them an inner sum with a second reader and one from another block stay. A second `share` only merges literals |
| [use_counts](modules/use_counts.coda), [use_counts_less](modules/use_counts_less.coda) | A second reader on the default edge keeps an inner sum in place. A load read only by the second case stays, as does a returned load. Removing that one argument makes the first load redundant after the store. The store can still trap |
| [repeated](modules/repeated.coda), [repeated_shared](modules/repeated_shared.coda) | Equal values below each other are shared. Those of two sides, of another type and of calls are not |
| [viewed](modules/viewed.coda), [viewed_less](modules/viewed_less.coda) | Words that a loop carries for [floats](../../../../coda/graph/shorter.md#floats-that-a-block-gets), one that is also read as a word, and two that stay words. `bits` and `from_bits` behind each other and of literals keep the bits of each NaN |
| [carried](modules/carried.coda), [carried_dropped](modules/carried_dropped.coda) | Inputs of a loop that never change go. Two that swap stay |
| [forwarded_inputs](modules/forwarded_inputs.coda) | Input 2 waits for 7, then for its replacement 3. An unreachable edge has no say. Changing the last argument to block 2 keeps both inputs of the loop |
| [join_inputs](modules/join_inputs.coda) | Each list starts with two copies of value 0. The first three results need the first value, the first disagreement and the rest of the list respectively. Only the fourth input of the join can go |
| [queued_inputs](modules/queued_inputs.coda) | When 3 becomes 0, input 4 goes on the stack. When 2 then becomes 1, input 4 still needs to hear when 1 becomes 0 in the next round |
| [paired_prefix](modules/paired_prefix.coda) | Case 1 alone gives both halves of the same word. Its lower half also comes from the default edge. Giving value 2 for the upper half in case 1 leaves no pair |
| [later_literal](modules/later_literal.coda) | Block 3 uses the value of block 2. When that value becomes a literal in the next round, only block 2 gains a literal |
| [chain](modules/chain.coda), [chain_straight](modules/chain_straight.coda) | Blocks join, two empty ones go, and an endless empty loop stays |
| [arms](modules/arms.coda), [arms_alike](modules/arms_alike.coda), [either](modules/either.coda), [either_less](modules/either_less.coda) | Ways that do the same become one, also in each other. A 0 and a 1 that a comparison decides are the comparison. Ways stay that differ in a charge, its number or its place, write, divide, end in other blocks, give 1 for 0, 2 for 1 or words of 64 bits, belong to another switch too, or that a number decides that is no comparison. In `either` tests of `x < y` and `y < x` with the same way out become one. They stay if the signs, the values, the ways or what these bring are others, if another block leads to the second, or if its switch has two cases |
| [joined](modules/joined.coda), [joined_less](modules/joined_less.coda) | `spend`, `enter` and `leave` charges join across allowed instructions and stop at each forbidden barrier and at the 2147483647 sum boundary |
| [waiting](modules/waiting.coda), [waiting_less](modules/waiting_less.coda) | Charges for room wait for a call, a `room` that somebody reads, an `enter` that may not find enough and the end. A question for room gets another number, up to both ends of a word. Where two ways meet with other sums each pays. A way back to a loop tells nothing about the room that the loop starts with. The function `named` calls all of these in a cycle that takes something, so that nobody knows how much they start with. The lines `waiting_uneven`, `waiting_below` and `waiting_unequal` each make one function take more than it gives, give more than it took, or meet with other sums, and then nothing waits |
| [shallow](modules/shallow.coda), [shallow_less](modules/shallow_less.coda) | Charges go where the room of the module is enough on every way from an export, up to the last byte. They stay with one byte less, in a cycle of calls and below it, in a function that a `ref` names, in one that nobody calls, and in the callers of all these. A question gets a sure answer or keeps its number, and so do all questions of a function that asks too often. Where all calls leave as much, a `room` is a number |
| [uneven](modules/uneven.coda), [uneven_less](modules/uneven_less.coda) | A function that is called twice at one depth knows its room. One that is called at two depths, that calls itself or that a `spawn` starts does not, and those that call it keep their charges. A thread has all of the room again, so what it calls keeps its `enter`, which traps |
| [shrinking](modules/shrinking.coda), [shrinking_less](modules/shrinking_less.coda) | `line` makes a function so small that it asks too often. `frames` behind it finds that, and the caller gives back its room before the call |
| [callable](modules/callable.coda) | A function that calls an import keeps its charges, and what it calls loses them. If the import can call back, all stay |
| [asking](modules/asking.coda), [asked](modules/asked.coda) | A question for room, for an older value and without any code goes in front of its loop, also with two ways into it and in a loop inside another one. It stays if its answer changes, if both edges lead on in the loop, if the way out leads to a block that others reach or needs a value of the first block, and if that block pays, can trap or has nine instructions. If one function keeps room, no question for it moves |
| [loads](modules/loads.coda), [loads_after](modules/loads_after.coda) | `store32`/`store8` forwarding and redundant `load32`/`load8` elimination across pure ops and writes; truncating `store8`, aliasing stores, calls, unused out-of-bounds loads and narrow-to-wide accesses stay |
| [followed](modules/followed.coda), [followed_less](modules/followed_less.coda) | A block with one way to it knows what its only predecessor read and wrote, through several blocks. One where two ways meet, one that a loop leads back to, and one behind a call know nothing |
| [behind](modules/behind.coda), [behind_less](modules/behind_less.coda) | A load finds an access at its address also behind seven or eight others |
| [reread](modules/reread.coda), [reread_less](modules/reread_less.coda) | A load takes what a block above it knows if no way between them has a store or a call. In a loop with a store the first block reads again, and the next one does not. Two ways that do the same store still bring two states, and what one side read helps neither the other side nor the block behind both |
| [rechecked](modules/rechecked.coda), [rechecked_less](modules/rechecked_less.coda) | One check asks for words side by side, also with stores, a `leave` and a division by 2 between, and for items of a list, whose addresses are products, and a check goes behind an equal one that dominates it. Beside them stand checks with something between that a run can tell or that may trap, with another base, with a lower address behind, or with a comparison that somebody else reads. Those stay. The large displacements in `high` and `apart` admit [one check](../../../../coda/graph/checks.md#shifted-fields) |
| [unread_loads](modules/unread_loads.coda), [unread_loads_less](modules/unread_loads_less.coda) | An unused load goes if its literal address or a [dominating check](../../../../coda/graph/checks.md#dominating-checks) covers every byte, even when another instruction reads the comparison. In `called` the call to `told` stays and the load after it goes. The load stays if it can cross the end of memory, wrap out of bounds or use a different index |
| [visited](modules/visited.coda), [visited_less](modules/visited_less.coda) | A load that nobody reads goes behind a load or a store of the same address, also over a call, in a later block and behind a loop. It stays if it has more bytes, if only one arm had the address, at the next word and where it is the first one |
| [flat_loads](modules/flat_loads.coda), [flat_loads_less](modules/flat_loads_less.coda) | [Five widths](forward.md#five-widths) share one list. In `unread` the first `load16` and `load64` can trap. Both repetitions go. A possible overwrite in the other functions keeps both loads |
| [hoisted](modules/hoisted.coda), [hoisted_after](modules/hoisted_after.coda), [hoist_actions](modules/hoist_actions.coda), [hoist_actions_after](modules/hoist_actions_after.coda) | Loop-invariant arithmetic chains, conversions, nested loops, sibling loops and diamond bodies hoist into ready preheaders; divisions, remainders, calls, actions, charges, two-entry loops and switch predecessors stay |
| [scaled_return](modules/scaled_return.coda), [scaled_return_after](modules/scaled_return_after.coda) | The product in `scale` and the return in `next` both start at cell 18. With `dead hoist` the return must forget the product's mark when the last unused addition goes. With `hoist dead` the loop keeps three instructions, using the factor from the entry block |
| [scaled_bases](modules/scaled_bases.coda), [scaled_bases_after](modules/scaled_bases_after.coda) | A product of a sum in a loop [gives the part that does not change](../../../../coda/graph/reduction.md#a-base-that-a-loop-scales) to the front, on either side, as a shift, of an inner product, in 64 bits and in the inner of two loops, which such a product can also leave as a whole. Beside a product whose base only turns out later to stay the same, another one still gets its part. One base with one factor is scaled once, and with two factors twice. A sum that something else reads, one with a literal, one where both parts change, and a factor that is no small literal stay |
| [offset_bases](modules/offset_bases.coda), [offset_bases_after](modules/offset_bases_after.coda) | A sum with a literal around a sum in a loop [gives the part that does not change](../../../../coda/graph/reduction.md#a-base-that-a-loop-scales) to the front together with the literal, in both orders. Two sums with one base and one literal share the new base, and two literals make two. A product and a sum around equal sums do not mix. A sum that something else reads, one where both parts change and one of 64 bits stay. The runs have a base that wraps to a valid address and one that ends right at the memory |
| [sunk](modules/sunk.coda), [sunk_after](modules/sunk_after.coda), [sunk_not](modules/sunk_not.coda), [sunk_entries](modules/sunk_entries.coda) | A value that only the way out of a loop or one arm reads [goes down there](../../../../coda/graph/reduction.md#a-value-that-few-ways-read), with what only it reads. One that both arms, an edge or the block behind them read stays, and so do a division, a load and a call. No value goes into a loop, but one goes to the arm in front of it. Of two switches on the way the value goes behind the lower one. In a function with a loop that has two entries all stay |
| [series_loop](modules/series_loop.coda), [series_dropped](modules/series_dropped.coda) | A loop made from a tail call loses the three inputs that no turn changes |
| [unused](modules/unused.coda), [unused_gone](modules/unused_gone.coda) | An input that only feeds itself goes. A division that may trap stays, and so does an unused call to endless recursion, the scenario `semantics_dead` |
| [pure_calls](modules/pure_calls.coda), [pure_calls_dead](modules/pure_calls_dead.coda), [pure_calls_shared](modules/pure_calls_shared.coda) | Unused calls to proven pure and total functions (0, 1 and 2 results, transitive purity, nonzero literal division, diamond CFG) go in `dead`, and dominated repeated calls are shared in `pure`. Unknown-divisor or zero division, `trap`, loops and mutual recursion stay |
| [pure_effects](modules/pure_effects.coda), [pure_effects_dead](modules/pure_effects_dead.coda), [pure_effects_shared](modules/pure_effects_shared.coda) | Unused calls to functions with any action, charge, transitive action or irreducible two-entry loop stay in `dead`, while pure calls are shared across `write` in `pure` |
| [turned_pure](modules/turned_pure.coda), [turned_pure_less](modules/turned_pure_less.coda) | A division whose divisor `fold` finds. The call in `caller` can go only after that, though its own code is the same as when `dead` found nothing there |
| [hash](modules/hash.coda), [hash_joined](modules/hash_joined.coda) | A loop over helper functions. After two rounds of `inline` nothing calls the helpers |
| [series](modules/series.coda), [series_loop](modules/series_loop.coda) | The tail call of `series` becomes a jump, since two of its five inputs change. That of `ramp` stays with `loop`, with two of four |
| [moved](modules/moved.coda), [moved_less](modules/moved_less.coda) | A function goes to the only tail call of it, with its loops and its own tail call. One stays if two functions go on with it, if it is also called, exported or in a `ref`, or if it goes on with itself. One that only returns what it gets goes to each tail call |
| [moved_call](modules/moved_call.coda), [moved_call_less](modules/moved_call_less.coda), [stayed](modules/stayed.coda), [stayed_less](modules/stayed_less.coda) | A function goes to the only call to it: with a loop, into a loop, with one block, with two results from two places, and with a tail call at its end, which becomes a call. One stays that never comes back, that two calls name, that calls itself, and that is exported or in a `ref`. With `bring` one with a loop also stays if a loop of a function that starts once calls it, also where the loop is a tail call or came with another function |
| [moved_room](modules/moved_room.coda) | Two tail calls pass literals that their callees use twice. [Suite 86](../wire/README.md#the-way-back) leaves room for exactly one move |
| [moved_chain](modules/moved_chain.coda), [moved_chain_less](modules/moved_chain_less.coda) | A loop that turns through eight functions, each with a tail call to the next one. `all` makes one of them, and a loop with no call, at the place of the only call to it |
| [parted](modules/parted.coda) | Four loops that `once` changes and three functions with a tail call to the next one, on both sides of a function with many blocks. A pass that stops there finds the rest in the next request |
| [joined_bits](modules/joined_bits.coda), [joined_bits_less](modules/joined_bits_less.coda) | A sum less the common bits of its two words becomes an `or`, and less twice these an `xor`, in both types and orders. It stays if one word, one number or the order of the difference is another |
| [powers](modules/powers.coda), [powers_less](modules/powers_less.coda) | A product and a quotient with `1 shl n` become shifts, and the numbers before and behind a product become one, also around 2^32. Another base, a division of the power and one with a sign stay |
| [products](modules/products.coda), [products_less](modules/products_less.coda) | The upper half of two known numbers is a literal, and that of y and x is the one of x and y. It is no lower half |
| [factors](modules/factors.coda), [factors_less](modules/factors_less.coda) | A product of a product with two numbers has one, also around 2^32, if the first product stays for others and behind a sum. One of 64 bits and one with an unknown factor stay. The passes find the same one by one and as a group, where `dead` relies on the shorter form |
| [packed](modules/packed.coda), [packed_less](modules/packed_less.coda) | Two halves of one word that meet again are the word, a half of a word that two halves made is that half, and a shift computed on both halves is one shift, also with a quotient and a product by a power of two. A word whose upper half is 0 for sure needs no `wrap` in front of `extend_u`. Beside them stand halves of two words, a shift by 31 or 33, counts that do not add up to 32, unlike counts, a divisor of 9, a mask with one bit more, a shift with a sign and a shift of both halves by a count that nobody knows. These stay |
| [woven](modules/woven.coda) | A function of 64 blocks with two edges from most, which leaves rings of numbers where the next one has its values. That one has halves of words, and `fold` once followed a ring from the instruction behind an `extend_u` without end |
| [paired](modules/paired.coda), [paired_less](modules/paired_less.coda) | Two inputs of a block that are the halves of a word become one: in a loop, in either order, for two words that change places, with a way into the loop that has two numbers of its own, for two edges of one switch, and for a half with two partners, of which the first one takes it. Crossed halves, halves of two words, one input for both, a shift by 31, inputs of two blocks, a half that is no input and the inputs of a function stay |
| [embedded](modules/embedded.coda), [embedded_calls](modules/embedded_calls.coda) | Functions of several blocks in the place of calls: twice in one block, with several results, a tail call, a call and a trap. One that turns, calls itself, never returns or weighs one too much stays |
| [measured](modules/measured.coda), [measured_calls](modules/measured_calls.coda), [measured_bounds](modules/measured_bounds.coda), [measured_bounds_calls](modules/measured_bounds_calls.coda) | A light function goes into all ten calls. One of weight 16 goes into six calls and one of 11 into eight, but not into one call more, and not if an export, a tail call or a `ref` needs the function too. One with 20 blocks and one with 120 instructions go, and those with one more stay. For `absorb` they all go |
| [growth](modules/growth.coda) | Six calls to a heavier function just fit into the half that a module may grow by. With one charge less they do not, and the light calls still go |
| [detours](modules/detours.coda), [detours_taken](modules/detours_taken.coda) | Edges with literals pass one block, two and eight, with their charges, output and a division by 0, to a case, to a default and to a place that others reach too. They stay in front of the first block of a loop, a call, a ninth operation, a 33rd instruction, a number that nobody knows and a value that is needed later |
| [threaded](modules/threaded.coda), [threaded_after](modules/threaded_after.coda), [thread_actions](modules/thread_actions.coda) | The numbers 1 and 0 of a test decide the next switch, and the one behind it. A literal of the passed block that is needed later moves to the first block |
| [spared](modules/spared.coda), [spared_less](modules/spared_less.coda) | What [`spare`](../../../../coda/graph/embed.md#a-module-that-stays-short) writes into calls inside and outside of a loop, and what `embed` does with the same module |
| [ignored](modules/ignored.coda), [ignored_less](modules/ignored_less.coda), [unheard](modules/unheard.coda), [unheard_less](modules/unheard_less.coda) | An input that a function hands on in a circle but never reads goes with `given`, and a result that no call reads or that is always the same with `unread` |
| [doubled](modules/doubled.coda) | Three blocks add a number to itself six times each. To follow both operands each time would take 262,144 steps for one edge |
| [foreign](modules/foreign.coda), [foreign_local](modules/foreign_local.coda) | Calls of an import that nobody reads, that repeat and that get one number stay as they are, and so does an import that nothing calls. A number that every call gives goes into a function here too, also through the memory if no import comes between the store and the load (`imports_given*`). In the second module `peek` is an ordinary function, and the same passes change each of these calls |
| [inexact](modules/inexact.coda), [inexact_less](modules/inexact_less.coda) | With floats, only two equal operations with the same order of operands become one, and an unused one goes unless it can trap. x + 0, x * 1, x - x, x / x, sums in another order, and sums of literals stay. In `round` the root moves but the product takes the previous result and stays |
| [coefficients](modules/coefficients.coda), [coefficients_once](modules/coefficients_once.coda) | In `scale` the loop adds twice a square root divided by an input. All six instructions that make this number move together. In `checked` the root moves but the two conversions to words stay behind their charges |
| [referred](modules/referred.coda), [referred_less](modules/referred_less.coda) | A call through a reference stays where nobody reads it and where it repeats, and nothing is known about the memory or joined over it. A function with a `ref` to it stays with all its inputs, although each call by name gives one number. In the line `references_direct` that call is by name as well, and `given` takes the inputs |
| [ordered](modules/ordered.coda), [ordered_less](modules/ordered_less.coda) | Two equal atomic forms stay two, also if nobody reads them, and so does each fence. No plain load takes a word from in front of one, and no charge joins over one. The lines `handed_*_store`, `handed_fence` and `handed_*_behind` put one between a store and the call that reads it |
| [started](modules/started.coda), [started_less](modules/started_less.coda) | Two equal starts stay two, also in functions whose calls repeat. No load takes a word from in front of a `spawn` or a `join`, no `enter` joins over one, and a function that is only started stays |
| [started_given](modules/started_given.coda) | A start with the same numbers as every call takes no input from its function, and it stands between a store and the call that reads it |
| [answers](modules/answers.coda), [answers_less](modules/answers_less.coda) | A number goes behind a call of a function that always returns it: one that fails only if it itself fails, one that hands on what another one returns, one word of two and one of 64 bits, and what comparisons of such words say. Nothing changes for a function with two answers, one whose answer changes in the second round of a loop, one that never comes back and a call through a reference |
| [halted](modules/halted.coda), [halted_less](modules/halted_less.coda) | Nothing stands behind a check that always fails and behind a call to a function that never comes back, also through other calls and a tail call. A function that returns on one path does, and so may one that calls itself for ever |
| [summed](modules/summed.coda), [summed_less](modules/summed_less.coda) | A number that every call gives, but that `all` only knows after its last `embed` |
| [handed](modules/handed.coda), [handed_less](modules/handed_less.coda), [halves_given](modules/halves_given.coda), [halves_given_less](modules/halves_given_less.coda), [halves_late](modules/halves_late.coda), [halves_named](modules/halves_named.coda), [halves_named_less](modules/halves_named_less.coda) | Numbers that every call gives, through chains, two recursions and the memory (`handed_*`), also with imports and threads (`handed_import*`). Plus [halves of a word](../../../../coda/graph/wholes.md) over calls: joined behind statuses, calls, tail calls, returns, recursion and `from_bits` floats, beside halves read apart, late joins and referenced functions |
| [brought](modules/brought.coda), [brought_less](modules/brought_less.coda) | A load whose ways in [know different words](../../../../coda/graph/checks.md#what-a-load-knows), a block with a word for two others, stores that the next one covers, and beside them what has to stay |

In [floats.txt](floats.txt), `scale_four` adds 2 × √9 / 2 four times. Dividing
by negative zero gives negative infinity, while 0 / 0 makes a canonical NaN.
In `checked`, −1 makes the root a NaN and the first conversion traps after two
units. With 2³² the root fits a signed word but the input does not fit an unsigned
one, so five units are spent. Zero turns must skip both conversions. In
[passes.txt](passes.txt), `coefficients_fit` counts a literal used twice by one
product just once. With only one place left, `coefficients_full` moves neither.

These answers were checked by hand. Three comparisons of runs look for wrong
numbers. The first and the last use the longest order of all passes:

- Each completed run of runs.txt, arithmetic.txt, brief.txt, actions.txt,
  remaining_actions.txt, access_actions.txt, loop_actions.txt, sends.txt, flat.txt,
  rewrites.txt, data.txt, floats.txt, references.txt, atomics.txt, threads.txt, vectors.txt
  or features.txt keeps its output and units, including all 532 results in numbers.json.
- [sweep.lyr](sweep.lyr) writes a function for each operation. It compares the operation
  on a literal, which a rule can change, with the operation on an input of the same
  value. It goes through all 8-bit numbers x, with eight numbers on either side, for
  both types. For addition and subtraction it also undoes each offset and compares with
  a second copy of x that travels around the loop. [sweep.txt](sweep.txt) has the runs.
  In its last line an input differs from its literal, so that run has to find a
  difference.
- Each generated module runs before and after.

[bounds.lyr](bounds.lyr) checks [bounds](../../../../coda/graph/bounds.lyr) and
replacements on every pair of intervals from [ten endpoints](samples.lyr).
Allow loose bounds but require exact replacements at every listed input.
[distances.lyr](distances.lyr) checks [loops](loops.md#strided-gaps) in two runs.

For [bit facts](../../../../coda/graph/bounds.md#bits-of-a-word) it also takes
every three-bit number with every mask of fixed bits and repeats both in the
top three bits. For all 4,096 pairs, each bit of the sum, difference, literal
and variable products, AND, OR and XOR must fit the answer. The difference
must meet its lower bound. Check squares, joins, all shifts and all single-bit
divisors. For all 81 four-bit masks, require exact scaling by ±2^i and exact
sums and differences for all pairs. Check products by 3, 7, 11, 15 and 33
at every shift and all 8^4 affine products at three values. Enumerate keys
for 11,016 four-bit intervals with masks. Require exact `capacity` and both
ends from `ceiling` for nonempty sets. Check all words and all odd words too.
In [stretched](stretched.lyr) `b4095` keeps both products, `b4096` just the
first. Identity scales in `y4095` and shifts in `z4095` must leave a row free.
Compare the last index, exit and trip count with repeated addition for
every seed, step and limit from 0 to 15. Repeat with the seed and limit at
the top of the word. Walk a second input up and down near both ends.
Every visit from halfway through the loop to its exit must fit the bounds.

[Conflicting masks](modules/mask_conflicts.coda) force a bit on in one
operand and off in the other. Try both orders, an input from a join, a
literal and a comparison inside a loop. In `distance` the difference can
be 4 or 8. Its low three bits still vary. In `possible` the operands can
be equal. In `ordered` they can differ by one or occur in either order.

[Masked switches](modules/masked_switches.coda) try a forbidden bit in
a short interval and a required bit in a long one. In `incoming` the
numbers 1 and 5 at a join rule out 3. In `loop` a step of 4 also rules
out 3. In `filtered` an even key can be 8 or take the default. Only 9
would pass 2 to the join, so its low bits are always `01`. Change 9
to 10 to restore the check. Keep the traps in `possible` and `free`.

[Covered switches](modules/covered_switches.coda) pass zero on the default.
In `dense`, `both` and `path` the named cases cover the interval. In
`sparse`, `sign` and `join` they cover every assignment to the free bits,
including the sign bit in `sign`. In `hole`, 512 is impossible and
1025 still takes the default. In `full` a width of 2^32 must not wrap
to zero. Keep both traps and the first check in `path`.

[Clipped switches](modules/clipped_switches.coda) narrow the keys of
`x & 1025` from one end or both. In `middle`, only 6, 7, 18 and 19 fit
the masks between 6 and 19. In `across`, 3 and the first two unsigned
words with the sign bit set survive. Keep the checks that establish
these bounds and the reachable defaults in `missing` and `unknown`.

[Single keys](modules/single_keys.coda) leave one value in a wide
interval. In `later`, 1024 is the third label and the only possible
one. In `shared` the chosen edge passes the original input. Compare
`alone` and `either`. Both keys are below 1024 after the check, but
the extra low bit in `either` can still take the default and trap.

[Masked bounds](modules/masked_bounds.coda) round the ends of an interval.
In `lookup`, keep the early return and the load. Only 0 and 1 can
reach the array. Change the mask to 1027 or shorten the array to one
element to restore the index check. In `order` both operands need
rounding. In `edge` the argument must be zero. In `scope` the two
arms must give different answers for the same comparison.

[Path arithmetic](modules/path_math.coda) uses these intervals for
offsets, strides, differences and sums of two masked values. Check both
arms of `other` and the wrap at zero. Division by a known one goes away
in `unit`, but `divide` must still trap at zero. Shorten the array or
increase the stride to bring back the corresponding check.

[Loop bounds](loops.md) covers the seed intervals, coupled steps,
relative indices and guards used to remove checks from counted loops.
It includes the first visit to an equality target across wrap.

[Lane pairs](modules/lane_pairs.coda) starts two pointers from a common
base. Check the emitted blocks for a distance of 16 bytes (no alias test)
and 4 bytes (scalar). In `fork` one switch can supply either distance,
so the vector loop still needs the test.

[Lane residues](modules/lane_residues.coda) checks variable distances.
In `aligned` both pointers are multiples of 16. In `common` only their
difference has that guarantee. In `near` a four-byte gap can carry the
first word through the entire copy, so keep the test. In `both` the
second store puts both orders at risk. Gaps of 15 or 17 modulo 32 need
a test. A multiple of 32 is safe [even at zero](loops.md#equal-starts).

The eleven stores in `eleven` give 55 ordered pairs to check. A common
factor of 16 rules out all 55 hazards, even for coincident addresses.
Reducing it to 4 leaves 45 pairs but only eight different tests.
Check the [emitted loops](modules/lane_residues_less.coda), the last
word and the scalar tail. See [shared tests](loops.md#shared-tests) for the limit.

In [apart](apart.lyr) `x23` both `fold` and `ranges` recover 23 × 15,000 addresses.
See [alignment](modules/aligned_indices.coda), [shifts](modules/aligned_shifts.coda),
[strides](modules/scaled_indices.coda) and [fields](modules/record_parts.coda).

[kept.lyr](kept.lyr) reads [calls](modules/calls.coda) with a 66-byte limit on functions
whose blocks the verifier can save. It restores `even` at a different address. At
exactly 66 bytes, `odd` must stay off the [shelf](../../../../coda/graph/files.md). A
second run makes `odd` return a missing value and checks the refusal. The first run also
puts the blocks of 48 functions on the shelf, which has no room for all of them, and
compares what comes back with what it put there.

[priced.lyr](priced.lyr) compares the reader's counts with the
[work](../../../../coda/graph/work.lyr) of walking the code. Check each function's end
and work, the total including imports and the number of bytes of complete records. The
verifier then needs its tables back. [pointed](modules/pointed.coda) reaches a call by
reference in the second function. [references](modules/references.coda) has signatures
in lists of types, so the whole module needs a walk. In `r2` two functions each make 128
calls to a function with 128 results.

In the `p` cases of [apart.lyr](apart.lyr), `f0` calls `f1` twice with another call in
between. That takes two words for the two callees. Then 163 functions call 162 different
functions each. Including the end of each function, `p46` takes exactly 26,622 words of
four bytes. In `p47` the last function no longer fits. In `p48` even the preceding one
needs a walk, including its last call to `f1`. The work for `pN` is 82,912 plus three
cells for each of the N extra calls.

In the `k` cases `f0` calls a function of three blocks many times, one of two blocks twice
and one of a single block once. With 30 calls all fit into the 96 blocks that `embed` allows
for `f0`. With 31 the calls of three blocks stay, and the other three still go. In the `m`
cases one function has a single call and too much weight for the room that light ones leave.
It goes in any case, and with one charge more in the module the light ones do, too. For
`absorb` 126 calls of three blocks fit into its 384 blocks, and 127 do not. In the `a` cases
`f0` calls a function of weight 16 ten times, which only `absorb` replaces. With 26,628
charges the module has less than 80,000 units, and with one more `absorb` is `embed`.

In the `w` cases `f0` has many stores of one literal and goes on with `f1`, which has as
many. In Wire v2 each store names two constants, and 8,192 stores have as many as a
[function can have values](../../../../coda/graph/wire.md#the-way-back). So with 4,096 in
each function `move` makes one of both, and with 4,097 it leaves both.

The suite plants nineteen mistakes. The sweep catches `x - 0` giving 0. A wrong count of
new values must leave the old code intact. The third takes inputs from functions but
not from their calls, and then no function may change. Two are in `thread`. One takes the
wrong way at a switch, which a run notices. The other lets an edge pass a value that is
needed behind it, and the verifier refuses that. Three are in `frames`. One forgets what
an `enter` in front of a question takes and one what the callers have taken, and runs
notice both. One changes no function above 60 bytes, and then no other one may change. The
passes behind it have to do then what they do without it. One is in `once`, which moves a
question although its first block has a value that is needed behind the loop, and the
verifier refuses that. Runs notice the last ten. In `loads` a loop starts with the memory
in front of it, or a call leaves what was known about the memory as it was. In `checks`
one check stands for two and asks only for its own. In `ahead` a limit forgets what is
added to its number, in `abreast` a store may be too near behind a load, and in `across`
the last lane has no test, and in `hoist` two products wrongly share a base across factors. In `wholes` the lower half comes twice (run), a tail call disagrees (verifier), or a full caller keeps old code while its callee returns one word (run).

Two more have no mistake, but less work for a request. With one a small module shows that
the [price](../../../../coda/graph/README.md#size-of-a-request) of new code counts the words
of its signatures. The other one reads [parts.txt](parts.txt), where a pass goes over the
functions of a module [in several requests](../../../../coda/graph/groups.md#a-pass-in-several-requests):

```text
NAME | MODULE | PASS | REQUESTS | ANSWER
```

After so many requests the module has to be the one that a single request gives, and
`ANSWER` is `-`. In three lines `ANSWER` is the report of what is left. In `waiting_inline`
the second request finds a function that has lost its calls, so the module gets larger than
the 663 cells of a single request. In `parted_move` the function `middle` already holds
`last` when `first` gets it, which makes 562 cells and not 557. In `large_function` one
function is too much for any.

### Imports behind the passes

No pass knows what an [import](../../../../coda/graph/imports.md#what-a-module-promises) does.
[roam.lyr](roam.lyr) writes modules at random whose loads and stores meet an import again and
again at a few places. passes.lyr puts a function in the place of the import, once in front of
the passes and once behind them, and the interpreter has to give the same answer. The
function does all that the reach allows:

| Reach | The function |
| --- | --- |
| `args` | Reads and changes the range that it gets |
| `memory` | And a word somewhere else |
| `all` | And calls an export, which changes one more |

The suite takes 20 modules for each reach. 1,000 for each have shown no difference, while the
optimizer whose `loads` ignores calls fails for 51 of the first 60.

### Steps

A pass can also make a program slower. Each line of [steps.txt](steps.txt) pins how many
instructions the engine runs for the compiled module, before and after all passes:

```text
NAME | MODULE | REQUEST | STEPS BEFORE | STEPS AFTER
```

The counts do not depend on the machine. A better compiler or pass changes
them, and then the new numbers belong in the table. [moves](modules/moves.coda)
has to stay as it is, because a loop would cost steps there. The line `moved_once` pays two
steps more, for the engine counts a call as one. Its way back is now a jump with a value.
The line `loop_unused` shows what the [guess of
`loop`](../../../../coda/graph/README.md#passes-on-calls) can cost: five steps for
a function that never turns.

## Modules without words of 64 bits

[Suite 80](halves.lyr) holds the [program that writes such
modules](../../../../coda/graph/halves.md) to the module that it reads. A line of
[halves.txt](halves.txt) has the form `NAME | MODULE | EDIT | ANSWER`, where the answer is
`= MODULE` for its text, `! LINE` for a refusal or `valid`.

- [split](modules/split.coda) has an `i64` in every place where one can stand, and
  [split_halves](modules/split_halves.coda) is what has to become of it, checked by hand.
- Runs of both pure tables, the action tables, sends.txt, both flat tables and data.txt
  that end must keep their output and units. All 532 results of numbers.json count.
- 40 modules of [each kind](generated.md) run in the interpreter, and once more after
  the passes. The tame and the wild ones also run in the engine. A crowded one is more than
  the engine takes, with or without an `i64`.
- [halves.wrong.txt](halves.wrong.txt) puts mistakes into the program, such as a carry that
  is lost or low halves with a sign. A stated run has to give another answer for each. Its
  form is `NAME | OLD => NEW | MODULE | REQUEST`.

[taken](modules/taken.coda) has two names already that the program wants for itself.

## Generated modules

[Try more seeds](generated.md) for each kind of module that [grow.lyr](grow.lyr) draws.
