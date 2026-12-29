# Coda graphs

A [Coda](../README.md) function is a graph of blocks. A jump supplies the
inputs of the next block. Here `@sum` adds the numbers from its input down to
one. Block `^1` takes the number left (`%1`) and the running total (`%2`).
Zero selects `^2`, which returns the total. For every other input, `^3` adds
the number to the total and jumps back with both new values.

## Wire v2

Start with [Try it](../README.md#try-it). Use the same Bash session at the
repository root, with `P` for the tools and `D` for the examples. Write the
[text](../.x/spec/wire-v2-text.md) and assemble the [binary module](wire.md)
that the rest of this page uses.

```bash
cat > "$D/sum.coda" <<'CODA'
coda 2 {
  export @sum
  @sum(%0: i32) → i32 {
  ^0:
    → ^1(%0, 0:i32)
  ^1(%1: i32, %2: i32):
    ? %1 { 0 ↦ ^2, _ ↦ ^3 }
  ^2:
    ← %2
  ^3:
    %3 := %2 + %1
    %4 := %1 + -1:i32
    → ^1(%4, %3)
  }
}
CODA
"$P/coda_asm" < "$D/sum.coda" > "$D/sum.cw"
"$P/verify" < "$D/sum.cw"
"$P/coda_dis" < "$D/sum.cw" > "$D/printed.coda"
cmp "$D/sum.coda" "$D/printed.coda"
```

All four commands after the text succeed silently. The
[assembler](asm.md) and [binary reader](wire.md#the-graph-of-a-module)
build the same graph and use the same verifier. The [printer](dis.md)
uses the spelling above. It also prints names when the module has them,
as in [this loop](../../tests/compiler/coda/wire/text/names.coda).

A typed literal such as `0:i32` is an operand. It has no value number.
The jump passes it to the second input of `^1`. Within each function the
numbers count parameters and instruction results in order, starting at zero.
A block comes after every block that dominates it. See the
[execution rules](../.x/spec/semantics.md#execution) and the commands to
[run](#run-a-module), [compile](#compile-a-module) and
[optimize](#optimize-a-module) this module.

## Form

A module is `coda 2 {`, its declarations and `}`. The
[text notation](../.x/spec/wire-v2-text.md) has all of its rules, and this part says what
a module can do. Declarations stand in this order, each kind left out if there is none:

```text
coda 2 {
  memory PAGES
  room BYTES
  type #0 := TYPE
  data ADDRESS = x"BYTES"
  imp @NAME = ORIGIN (INPUTS) → RESULTS !REACH
  export @NAME
  @NAME(%0: TYPE, ...) → RESULTS {
  ^0:
    ...
  }
}
```

`memory` and `room` are for the [actions](#actions) that need them. See [start
data](data.md) for `data` and [imports](imports.md) for `imp`. A `type` line names a
type that the module uses more than once, such as a [signature](references.md).

- A name matches `^[a-z][a-z_0-9]{0,95}$`. Functions have distinct names.
  Exports are a nonempty list of distinct functions of the module.
- A function has a result type, several as in `→ (i32, i32)`, or none as in `→ ()`, and
  at least one block. Its parameters are the inputs of block `^0`, which no edge may lead
  to. It can [need features](features.md).
- A block has a label with its inputs, as in `^1(%1: i32, %2: i32):`, its instructions
  one to a line, and an ending.
- A type is `i32` or `i64`, a word of 32 or 64 bits, a [float](floats.md), `f32` or `f64`,
  a [vector](vectors.md), `v128`, or the signature of a [reference](references.md), such
  as `fn(i32) → i32`. No instruction has a signed or an unsigned type. The operations
  that differ say which they mean. Narrower numbers live in an `i32`.

### Values

Values are numbered from zero through the whole function in the order of the text: the
parameters, the results of the instructions of block `^0` one after the other, the inputs
of block `^1`, and so on. A call defines as many values as its function has results. Some
[actions](#actions) define none. Every other instruction defines one. A name can stand in
place of a number, as in [this loop](../../tests/compiler/coda/wire/text/names.coda). A
number has to be the one that the value gets (T6).

An operand is an earlier value or a literal such as `7:i32` or `-1:i64`, which gets no
number. A decimal literal is a signed number and a hexadecimal one such as `0xffffffff:i32`
gives the bits. One out of the range of its type is T5. The value of an operand has to be
visible: it belongs to the same block or to one that dominates it, which means that every
path from block `^0` passes through it. A block that no path reaches is checked like any
other, and sees only its own values. So blocks stand behind those that dominate them, and
an operand is known to be computed whenever it is used.

### Instructions

The text below writes `%r :=` for one result. Every operator also has a spelling in
[ASCII](../.x/spec/wire-v2-text.md#4-canonical-unicode-symbols-and-ascii-input-aliases),
such as `*` for `×`.

| Instruction | Inputs | Result |
| --- | --- | --- |
| `%r := a + b`, `-`, `×` | Two words of one type | The result modulo 2^32 or 2^64 |
| `%r := a mul_high_u b` | Two i64 | The upper 64 bits of the whole product, which has 128, of numbers without a sign |
| `%r := a ÷u b`, `remu` | Two words of one type | Quotient and remainder of unsigned numbers |
| `%r := a ÷s b`, `rems` | Two words of one type | The same for signed numbers, rounded toward zero |
| `%r := a & b`, `\|`, `⊕` | Two words of one type | And, or and exclusive or of each bit |
| `%r := a ≪ b`, `≫u`, `≫s` | Two words of one type | a shifted by b modulo the width. `≫s` copies the sign bit |
| `%r := a = b`, `≠`, `<u`, `<s` | Two words of one type | 1 or 0 as an `i32` |
| `%r := wrap a` | An `i64` | Its low half as an `i32` |
| `%r := zext a`, `sext` | An `i32` | The same unsigned or signed number as an `i64` |
| `+.`, `=.`, `f2s.i32` and thirteen more, `splat`, `lane`, `vadd` and twenty-three more | | The operations on [floats](floats.md) and on [vectors](vectors.md) |
| `%r := @f(a, ...)` | The inputs of f, which can be an [import](imports.md) | The results of f |
| `%r := &@f` | | A [reference](references.md) to the function f |
| `%r := cpu(x64.avx2)` | | An `i32`, 1 if the processor has this [feature](features.md) |
| `%r := (%f)(a, ...)` | A reference and the inputs of its function | The results of its function |

### Actions

An action reads or changes something beside the values. Its inputs and results are `i32`,
except for the word of `ld64` and `st64`. Addresses and counts are read without a sign.

| Action | Inputs | Result and effect |
| --- | --- | --- |
| `%r := ld8 [a]` | An address | The byte there, from 0 to 255 |
| `%r := ld16 [a]` | An address | The two bytes from there on as a number from 0 to 65535, the lowest one first |
| `%r := ld32 [a]` | An address | The word of four bytes from there on, the lowest one first |
| `%r := ld64 [a]` | An address | The `i64` of eight bytes from there on, the lowest one first |
| `st8 [a], b` | An address and a word | No result. Writes the low byte of b |
| `st16 [a], b` | An address and a word | No result. Writes the two low bytes of b, the lowest one first |
| `st32 [a], b` | An address and a word | No result. Writes the four bytes of b, the lowest one first |
| `st64 [a], b` | An address and an `i64` | No result. Writes the eight bytes of b, the lowest one first |
| `mcpy [a], [b], n` | Two addresses and a count | No result. Writes the n bytes from b on to a and behind it, as if all were read before the first is written |
| `mfill [a], b, n` | An address, a word and a count | No result. Writes the low byte of b n times from a on |
| `%r := read` | | The next byte of the input, or -1 at its end |
| `write a` | A word | No result. Adds the low byte of a to the output |
| `%r := send s, [a], n` | The number of a stream, an address and a count | Gives the n bytes from the address on to the stream, behind all that `write` has added, and traps if one of them is outside of the memory. With a count of 0 the address can be the first one behind it. The result is how many of them the system took, or a number below 0 |
| `chk a` | A word | No result. Traps if a is 0 |
| `spend n` | | No result. Takes n units from the budget of the run, from 0 to 2147483647 |
| `enter n` | | No result. Takes n bytes of the room for frames, and traps if fewer are left |
| `leave n` | | No result. Gives n bytes back |
| `%r := room` | | How many bytes are left |
| `stop a` | A word | No result. Ends the run with the low byte of a as its status. A producer puts `⊥` behind it |
| `ald`, `ast`, `armw`, `acas`, `fence`, `ld128`, `st128` | | The [atomic forms](atomics.md), and the accesses to [vectors](vectors.md) |
| `spawn`, `join`, `wait`, `wake` | | The start, the end and the sleep of a [thread](threads.md) |

Every [Linux](../system/README.md#linux) lowerer, [aarch64 macOS](../arch/aarch64/README.md),
the interpreter and the compilers for [commands of WASI](#compile-a-module) have `send` and
`stop`. The [board](../arch/thumbv7m/README.md) lowerer and `compile` refuse them as
`unsupported instruction`, since a plain module has no host for them. The
interpreter, the [compilers for WebAssembly](#compile-a-module) and
all [lowerers](../machine/README.md#ranges-of-the-memory) have `ld16`, `ld64`,
`st16`, `st64`, `mcpy` and `mfill`. A program for a board has no `i64`, and
[narrow](halves.md) writes `ld64` and `st64` with accesses of four bytes. The six
are the first part of the [profile F0](../.x/spec/extensions.md#f0).

`mcpy` and `mfill` trap if one of their bytes lies outside of the memory, and then they
have written nothing. With a count of 0 an address can be the first one behind the memory,
as for `send`.

A module that loads, stores, copies, fills or sends says how much memory it needs, with
`memory PAGES` in pages of 65,536 bytes. One with `enter`, `leave` or `room` says how many
bytes of room its frames have together, with `room BYTES` from 1 to 2147483647.

[Try a load and store](../examples/README.md#memory-bounds) at the last
byte of two pages and at the first address outside them.

### Endings

| Ending | Effect |
| --- | --- |
| `← a, ...` | Leave the function with its results |
| `→ ^b(a, ...)` | Continue in block `^b` with these inputs |
| `? a { n ↦ ^b(x), ..., _ ↦ ^c(y) }` | Compare the `i32` a with each n and take that edge, or the edge of `_` if none is equal |
| `⇒ @f(a, ...)` | Leave the function and call f in its place, which has the same results |
| `⇒ (%r)(a, ...)` | The same through a [reference](references.md) `%r` |
| `⊥` | Trap, which stops the run |

A switch has at least one case, and its cases ascend as signed numbers, so
no two are equal. It always has the edge of `_`, so there is no value
without an edge. An unwanted value goes to a block that traps.

## Nothing is undefined

Every instruction of a valid module has one result or one trap for every input. Division
traps for a divisor of zero and nowhere else: the smallest number divided by -1 is
itself with the remainder zero, as [integer
division](../../lyren/.x/spec/16-division.md) requires. A shift takes its count modulo
the width, so it has a result for every count. A load or a store traps outside of the
memory before it changes anything. Inside, every byte has a value from the start, 0 or
that of the [start data](data.md).

A language can be stricter than the instruction. In Lyren a shift by the width or more
[fails](../../lyren/.x/spec/30-execution.md#operation-preconditions), and so does a
division by zero. A lowering from Lyren emits that comparison as a `switch` with a
failure edge in front of the instruction. It drops both only on checked evidence that
the input is in range. The [rule for the
optimizer](../optimizations/rule.md#what-every-instruction-does) says the same.

There is no flag that promises something about an operation, no value that poisons
others and no ending that claims it is never reached. The rule also
[lists](../optimizations/rule.md#what-coda-cannot-say) what has no encoding and why.

So a pass may use only what the module shows or what a checked fact says, and otherwise
it keeps the check. Facts will name functions and values by their numbers, so
instructions need no new form. A reader must be able to check a fact again. No kind of
fact is defined yet, so the format has no place for one, and a reader refuses what it
does not know.

A guess, such as one from a profile, is a switch that tests it. One edge
leads to the version for the guess and the other to the ordinary code.

## Refusals

The verifier is silent for a valid module. On refusal it writes one line to
standard output and exits with status 1. For example, take just the eight
bytes of magic from [the binary module](#wire-v2).

```bash
head -c 8 "$D/sum.cw" | "$P/verify"
```

Expect `D1@8`. Byte 8 is the first missing byte. Give the verifier the
complete file again to see it succeed. [Wire v2 decoding errors](wire.md#answers)
start with `D`. The [assembler](asm.md#answers) reports text errors with `T`.

Then the graph is checked, one function after the other. A refusal such as `G2@sum.3.1`
names the function, the block and the instruction, where the ending counts as the
instruction after the last one. The offsets of the text play no part, so passes can
check their own output. Start data belongs to no function. Without a memory for it the
refusal is `G7@data`, and it comes first. [Imports](imports.md#refusals) and then
[exports with a reference](references.md#refusals) follow.

| Code | Reason |
| --- | --- |
| G1 | An operand is not an earlier, visible value |
| G2 | An input has another type than the place requires |
| G3 | A return, an edge or a call has another number of inputs |
| G4 | An edge leads to no block or to block 0 |
| G5 | A case of a switch is not greater than the one before it |
| G6 | A tail call to a function or a reference with other results, or to an import |
| G7 | A load, a store, an [atomic form](atomics.md#refusals), an `mcpy`, an `mfill` or a `send` in a module without memory, or `enter`, `leave` or `room` in one without room. Also start data without memory |
| G9 | More than 16,384 values, a block with more than 65,535 instructions, or a reference with one [signature](references.md#limits) too many |
| G10 | A [reference](references.md#refusals) to an import, or in the inputs or results of an export |
| G11 | An [order](atomics.md#orders) that an atomic form does not permit. This comes before a missing memory |
| G12 to G14 | A [thread](threads.md#refusals) for an import or a function with results, or in a module with `spend`, an export that takes or gives a [vector](vectors.md#instructions), as `G13@exports.NAME`, and a function that needs a feature, named [without a guard](features.md#guarded-functions) or exported |

Within a function the targets of all edges come first (G4). After that the blocks are
checked in order and their instructions in order. For each one the number of inputs is
compared first, then each operand from left to right: its value, then its type. The
second operand of a pair must have the type of the first. A missing memory or room (G7)
comes before the operands. The cases of a switch are checked in order, each against the
one before it (G5) and then as an edge.

| Limit | |
| --- | --- |
| Functions, and names in all | 4,096 |
| Bytes of all names, each with one more | 65,536 |
| Blocks of a function | 4,096 |
| Instructions of a block | 65,535 |
| Values of a function | 16,384 |
| Cases of a switch | 1,024 |
| Cells of a function | 240,000 |
| Cells of a module | 1,200,000 |
| Pages of memory | 65,536, which is 4 GiB |
| Bytes of start data | 16,777,216 |

The graph stores numbers in cells of two bytes. [code.lyr](code.lyr) lists
the cells of every form. The function `sum` above takes 45.

A native tool has a [budget of instructions](../../lyren/compiler/backends/native/README.md)
of five billion units for each MiB that it asks for, and ends with status 1 and no answer
when it has spent them. So each tool first counts the work for a module, which is its cells,
sixteen more for each block and each import, and one for each result of a call.
[Signatures](references.md#limits) count too. The verifier asks for 13 MiB. For more than
1,900,000, where 25 bytes of [start data](data.md) count as one, it prints `unsupported
size` and ends with status 1. Checking takes at most 28,000 units for each one of these.
Only a text with much white space, or with very long names in most calls, can still spend
the budget. None of this is a verdict about a module.

The largest tool of this repository is the [generator](../../lyren/generate/README.md). In
December 2026 its image had 249,693 records. The module took 532,000 cells and 808,000 units
of work, and 642,000 and 992,000 after the passes. The longest image that
[C0](../../lyren/bootstrap/b0/README.md#length) writes has 557,056 records. With the same shares
that is a module of 1,430,000 cells and 2,220,000 units, so the reader and the verifier take any
program of C0 that looks like this one. The [optimizer](#size-of-a-request) takes less, since
it does more for each unit. A lowerer can take [several runs](../machine/README.md#several-runs),
but each of them reads the whole module.

## Run a module

The [reference interpreter](run.lyr) defines what each instruction does. It
reads a line with the fuel, the name of an export and its inputs, then a
module, which it verifies first. Inputs are signed decimal numbers, and an
`i64` is written as its low and its high half. Put program input immediately
after the last byte of a `.cw` module, as in
[reverse](../examples/README.md#program-input).

```bash
{ echo '23 sum 5'; cat "$D/sum.cw"; } | "$P/evaluate"
{ echo '22 sum 5'; cat "$D/sum.cw"; } | "$P/evaluate"
```

The [loop above](#wire-v2) prints `return 15` with 23 units and
`inconclusive fuel` with 22. Count one initial jump, six switches,
five pairs of additions, five jumps back and one return. Each instruction
or block ending costs one unit. The [constant operands](wire.md#the-graph-of-a-module)
cost none.

The budget of a module that [spends units](#actions) is 4,294,967,295. A smaller
one stands behind the fuel, as in `100/40 main`. A [feature](features.md#who-answers) of the
processor stands behind both, as in `100+x86_64.avx2 main`. A request spells it so, and
not `x64.avx2` as a module does. What the module writes comes
first in the output and ends with a line break. The answer follows, and then a
line such as `spent 40` if the module has spent any units.

| Answer | Exit | Meaning |
| --- | --- | --- |
| `return A...` | 0 | The results as signed numbers, an `i64` as two halves. `return_as K A...` for [several outcomes](owned.md#in-the-interpreter) |
| `trap` | 0 | The run ended in a trap |
| `stop N` | 0 | The module ended the run with this status |
| `race N` | 0 | Two [threads](threads.md#in-the-interpreter) met at the byte N without an order |
| `exhausted` | 0 | The budget had fewer units left than the module wanted to spend |
| `inconclusive fuel` | 0 | No unit of fuel was left, or the run took more [steps](#run-a-module) than this tool can do |
| `inconclusive room` | 0 | The frames filled the 342,304 bytes for them, the code and block table do not fit together, or the module has more than 216 pages of memory (210 with [vectors](vectors.md#in-the-interpreter), 191 with [owned memory](owned.md#in-the-interpreter)) or more [start data](data.md) than fits. A module with [threads](threads.md#in-the-interpreter) has less room for each |
| `inconclusive import` | 0 | The module has [imports](imports.md), and this tool knows no foreign code |
| `inconclusive stream` | 0 | The module sends to another stream than 1, which is the output. This one takes every byte |
| `D...`, `P...`, `G...`, `unsupported size` | 1 | The [refusal](#refusals) of the module. Offsets count from its start |
| `malformed request` | 1 | The line does not have the form above |
| `unknown export` | 1 | The module does not export the name |
| `wrong number of inputs` | 1 | The export takes other inputs |

Code beyond 750,000 bytes uses the start of a table of 40,000 six-byte rows.
Each block needs one whole row after the code and before the [start data](data.md).
A frame has 16 bytes and 8 for each value of its function. A tail call
reuses the frame, so it can repeat without end.

This tool asks for 15 MiB, and so it has 15 times the budget of a tool with one
and takes modules of up to 600,000 units of [work](#refusals). It counts what its
own work costs in steps and stops with `inconclusive fuel` before that budget is
spent. A run has 3,000,000 steps less two for each unit of work for the module.

| Transition | Steps |
| --- | --- |
| Most of them | 1 |
| `&`, `\|`, `⊕` | 2 for `i32` and 3 for `i64`. The same in an [`armw`](atomics.md) |
| A division of `i64` words | 9 |
| An operation on floats | [1 to 8](floats.md#in-the-interpreter) |
| An edge or a tail call | 1, and 1 for each value that it passes |
| A call or a return | 1, and 1 for every two values. The same for a call through a [reference](references.md) |
| `send` | 1, and 1 for each byte |
| `mcpy`, `mfill` | 1, and 1 for every 32 bytes, or a part of 32 |
| A switch | As its edge, and 1 for every five cases, or a part of five, that it passes over after the first |

## Compile a module

[compile_main.lyr](compile_main.lyr) verifies a module and writes it as WebAssembly. The
output exports the same names and uses functions with several results and the tail calls of
WebAssembly 3. A module without imports, memory or actions has none of them here either.

Compile [the loop](#wire-v2) to a module that exports `sum`.

```bash
"$P/compile" < "$D/sum.cw" > "$D/sum.wasm"
```

A value waits [on the stack or in a local](webassembly.md), and an edge sets the inputs
of its target after it has read all its operands. A signed division has code around it,
since WebAssembly traps where the smallest number is divided by -1 and Coda does not. So
has an operation on floats that can [make a NaN](floats.md#in-webassembly). `mul_high_u`
takes the products of the halves. All others have an instruction that does the same.
[References](references.md#in-webassembly) need a table, and [atomic
forms](atomics.md#in-webassembly) an engine that knows the proposal for threads.

Actions and charges add only the WebAssembly sections that a module needs:

- A module with `memory` gets one memory whose minimum and maximum are its
  page count, exported as `memory` unless an export of the module already
  has that name. Each load and store emits the one of its width, such as
  `i32.load16_u` or `i64.store`, with alignment 1. `mcpy` and `mfill` emit
  `memory.copy` and `memory.fill`, which check before they write.
- [Start data](data.md) becomes a data section with an active segment for each of its
  own. An engine can have a limit for their number, such as 100,000.
- `chk` leads to an `unreachable` for the opposite of its test. The engine makes
  [some of them itself](webassembly.md#checks-that-the-engine-makes).
- `read` and `write` import `env.read: () -> i32` and `env.write: (i32) -> ()`
  only when used, shifting every defined function index in calls, tail calls
  and exports by the number of imports. `write` masks its operand to its low
  byte before calling `env.write`. For a WASI Preview 1 command and a component the
  function behind it stores one byte, so there the operand goes to it as it is.
- [Imports](imports.md#in-webassembly) from `"wasm"` stand behind these two. The exports of
  such a module keep the rules of a library.
- What is left of the room is [an input of the functions](webassembly.md#room) that ask
  for it, or else a mutable `i32` global. `enter n` checks with `i32.lt_u`.
- `spend` uses a mutable `i64` global that starts with the budget of 4,294,967,295 and a
  mutable `i32` global exported as `__coda_trap_code`. When fewer than `n` units remain
  (`i64.lt_u`), it leaves the budget, sets that code to 20 and executes `unreachable`, since
  WebAssembly has no distinct *exhausted* stop. So a host can tell the two apart.

WebAssembly has no jump to any place, so [shape.lyr](shape.lyr) finds a nesting for the
blocks. A block that several forward edges reach is a join. It stands behind a `block` inside
of the block that dominates it, and an edge to it leaves that `block`. A block with an edge
from behind opens a `loop`. Every other block has one edge to it and stands in its place.
A block that no path reaches is left out.

A module that the verifier refuses gets the same line here. A valid one can still be more than
this compiler does. Then it prints one of these lines and ends with status 1. This is no
verdict about the module, and the interpreter runs it.

| Answer | Reason |
| --- | --- |
| `unsupported imports` | The module has an [import](imports.md) that does not come from `"wasm"` |
| `unsupported instruction` | The module uses `spawn` or `join`, or, for `compile` alone, `send` or `stop` |
| `unsupported loop with two entries` | A loop can be entered at two blocks, so no nesting has its shape |
| `unsupported size` | The [work](#refusals) for the module and one unit for every 200 bytes of start data are more than 1,600,000 (`compile_wasi`: 520,000), there is more [start data](data.md) than fits, or its types, imports, table, memory, globals, exports and code take more than 1,048,576 bytes |

A WebAssembly engine has its own limit for the depth of calls and for memory size. Where
the interpreter says `inconclusive room`, an engine traps or stops at another depth.

[wasi_main.lyr](wasi_main.lyr) (`//coda/graph:compile_wasi`) compiles a module
with an exported `main : () -> ()` to a WASI Preview 1 command module. It
exports `_start`, `memory` and the module's exports, imports `fd_read`, `fd_write` and
`proc_exit` when used, and binds the F0 `start` [services](imports.md#services-of-the-process), which
[need a page](webassembly.md#what-a-host-needs-in-the-memory) of their own. With the line
`adapter` in front of the module an adapter can add 15 pages, with `poll` the module is [a
program that rests](poll.md), and with `front` it leaves its [first
bytes](webassembly.md#what-a-host-needs-in-the-memory) to the host. It refuses `unsupported missing
main`, `unsupported main signature` or `unsupported memory export`, and requires WASI Preview 1
for any `"wasm"` [import](imports.md#in-webassembly). A [component](../component/README.md)
needs no adapter.

`read` is one `fd_read` there. At the end of the input it gives -1, and an error traps.
`send` is one `fd_write`. A stream that the host does not have gives -5, the number of
Linux for an error of the device, and one that nobody reads -32. `stop` is `proc_exit` with
the low byte.

## Optimize a module

[optimize_main.lyr](optimize_main.lyr) verifies a module, runs passes over it and writes
the result as a module, [in the format](wire.md#the-way-back) of its input: `.cw` for
`.cw`. The first line
has the word `write` and then the passes in their order. With `report` it prints what they
did. With `some` it runs as many of them as [fit](#size-of-a-request).

```bash
{ echo 'write fold dead'; cat "$D/sum.cw"; } | "$P/optimize" > "$D/passed.cw"
cmp "$D/sum.cw" "$D/passed.cw"
{ echo 'report fold dead'; cat "$D/sum.cw"; } | "$P/optimize"
```

Neither pass changes [this loop](#wire-v2). The bytes match and the
report reads `cells 45 45`. For a call that disappears, see
[`area`](../README.md#try-it).

| Pass | What it does | Rows of the [plan](../optimizations/values.md) |
| --- | --- | --- |
| `fold` | Computes operations on literals. Replaces one that always gives an input or the same number, such as `x × 1` or `x - x`. Cancels [offsets](../../tests/compiler/coda/graph/modules/offsets.coda) in `(x + y) - y` and `(x - y) + y` with either order of the addition, even when the word wraps. Takes away [halves](shorter.md#halves-of-a-word) of a word that meet again, and a [`bits` and an `fbits`](shorter.md#floats-that-a-block-gets) that undo each other. A switch on a literal becomes a jump. Finds tests with a [shorter form](shorter.md) | S1, S2 |
| `dead` | Leaves out instructions, dead calls to proven pure and total functions, a `room` that nobody reads, and inputs of blocks that nothing needs | S5, I6 |
| `share` | Reuses a value if it has the same operation and operands, its block dominates this one and it [fits in the frame](tails.md#values-kept-by-sharing). A [dominating quotient](reduction.md#quotient-and-remainder) can also give a remainder. Takes the number of [an inner sum](shorter.md#sums-of-an-inner-sum) outside, so that sums with one root share it. The order of the operands of `add` and the like does not matter. It compares at most three unequal pairs for each value of the function, so an equal value may stay in a function where many have one hash | S4 |
| `pure` | Uses the results of an earlier call to the same proven pure and total function with equal operands when its block dominates this one | S4, I6 |
| `ranges` | Finds the least and the greatest number that a value can have, and decides operations, checks and switches by them | S7, S12, C4, K1 |
| `inputs` | Drops an input of a block if every edge gives it the same value or literal. An edge around a loop can also give it back to itself. Two inputs that are the [halves of a word](shorter.md#halves-that-a-block-gets) become one, and the [bits of a float](shorter.md#floats-that-a-block-gets) become the float | C3 |
| `line` | Makes a switch a jump if [all its ways do the same](arms.lyr). If they only differ in a 0 and a 1 that a comparison decides, the comparison itself goes on. Two tests of [`x < y` and `y < x`](either.lyr) with the same way out become one of `x ≠ y`. Joins a block to the only jump that leads to it. Leaves out an empty block that only jumps on | C1 |
| `thread` | Lets an edge pass blocks whose switch the literals of the edge [decide](thread.md) | C5 |
| `charges` | Joins two `spend`, `enter` or `leave` charges of one kind in a block if their sum is at most 2147483647 and nothing between them forbids it, as the [charge rules](../.x/spec/semantics.md#charges) allow | K5 |
| `frames` | Lets charges for room [wait](frames.md) until somebody can tell, and drops those that cancel out or surely find enough | K5 |
| `once` | Asks a question [in front of a loop](frames.md#a-question-asked-once) if its answer is the same in every round | [L7](../optimizations/loops.md) |
| `loads` | Drops a store that the next one covers, makes an input of a load whose word every way in knows, and takes the word of an earlier `st32`, `ld32` or `ld8`, or of an `st8` that is surely a byte, [instead of a load](checks.md#what-a-load-knows) at the same address, if no store and no call can come between. `ld16` and `ld64` stay | [M6](../optimizations/memory.md) |
| `checks` | Drops a check that is there already, and lets [one check stand for several](checks.md#one-check-for-two) of neighbouring addresses. Takes a [load that nobody reads](checks.md#a-load-that-nobody-reads) if a check or an access in front of it shows that it cannot trap | K1 |
| `gather` | Reads [a word that a program takes byte by byte](checks.md#bytes-that-make-a-word) with one load, and [writes one](checks.md#words-that-a-program-writes-byte-by-byte) with one store | |
| `bare` | Answers each [`cpu`](features.md#who-answers) with 0. As the only word of the line it stands for this pass and those of `all` | |
| `hoist` | Moves loop-invariant pure, non-trapping computations (and loop-local constants that feed them) out of single-entry natural loops into a ready preheader block, and [the base of a scaled sum](reduction.md#a-base-that-a-loop-scales) with them, moves [a literal](assured.md#what-a-loop-demands) there that a block behind the loop reads too, and lets [a value that few ways read](reduction.md#a-value-that-few-ways-read) go down to them. Shifts [a counter that only stops the loop](reduction.md#a-counter-that-only-stops-the-loop) and also recognises [two integer reductions](reduction.md) | [L2, L3, L5, L13](../optimizations/loops.md) |
| `ahead` | Asks once [in front of a loop](checks.md#checks-in-front-of-a-loop) whether the numbers of all its rounds stay below their limits, and then takes a copy of it without these tests | [L14](../optimizations/loops.md) |
| `abreast`, `across` | Compute a loop over numbers side by side [in lanes](vectors.md#loops-in-lanes), or one [around others](vectors.md#loops-around-others), so two or four rounds at once. Only `all lanes` and `bare lanes` have them, since some lowerers have no vectors | [V1](../optimizations/loops.md) |
| `sift` | Lets a loop that looks for a place where some bytes fit ask for [32 places at a time](vectors.md#loops-that-look-for-a-place). It comes with `lanes` too | [L13](../optimizations/loops.md) |
| `seek` | Lets a loop that looks for a byte ask for [eight of them at a time](reduction.md#a-byte-that-a-loop-looks-for). The loop has to read one byte of the memory a turn and do nothing else | [L13](../optimizations/loops.md) |
| `assured` | Asks [in front of a loop](assured.md) whether all its addresses are inside, and takes a copy of the loop without those checks if they are | [K1, L7](../optimizations/loops.md) |

Every pass also leaves out the blocks that no path reaches any more (C2). A pass
[finds out](stand.lyr) which value or literal can stand for each value and which
values are needed. [rewrite.lyr](rewrite.lyr) then writes the function again, and the
verifier checks the new code. If it refuses that code, the function stays as it was. The
report names the refusal, as in `dead main refused G1@main.0.0`. So a mistake in a pass
can never make a module invalid. It can still make a valid module that computes
something else. Only a [comparison of
runs](../../tests/compiler/coda/graph/README.md#passes) finds that.

- A division stays unless its divisor is a literal other than zero, since it
  may trap. `x / x` is not 1.
- A repeated division can share the earlier result. It only comes after the
  earlier one if that did not trap.
- A call stays when nobody reads its results unless [summary.lyr](summary.lyr)
  proves that its callee has no action, cannot trap and always terminates
  (no reachable CFG cycle and no call-graph cycle via a call or a `⇒`). `halt`
  also knows some that never come back.
- Two dominated calls to the same proven pure and total function with equal
  operands can be shared by `pure`, including across actions and for calls
  with several results.
- An [action](#actions) stays, and so does the order of the actions. Only a check goes that
  never fails or has [another one](checks.md), a load that an equal access dominates, or
  one [that nobody reads](checks.md#a-load-that-nobody-reads) and a check keeps in the
  memory. Any other may trap, and a store or a call clears known memory facts.
- A loop that decides nothing stays. It may run forever.
- [Inputs](inputs.lyr) starts with the inputs of reachable blocks after the entry. When
  a value stands for an input, only the inputs that received it need another look.
  They now depend on the replacement. This also works around a loop, where a value can
  come back to its own input. Arguments that already agree stay equal through later
  replacements. At a disagreement the pass remembers where to resume after the first
  argument. Later comparisons skip the others that agreed. Their edges still matter
  when looking for [halves of a word](shorter.md#halves-that-a-block-gets). Once an
  input has a replacement it needs no more notifications. At the end the pass follows
  replacements in reverse order of their rounds. Each then points straight to the
  value whose definition stays, even if that definition becomes a literal.

No pass runs another one. `line` and `inputs` show more to `fold` and `share`. A test that
is one value for all its uses tells `ranges` more, and `dead` takes what the others leave.
So this order does most of the work:

```text
line inputs fold share ranges line inputs fold share ranges dead line
```

The [passes on calls](#passes-on-calls) come first, as `inline inline loop uncalled`.

A program of C0 needs fewer of them. The line `all` stands for `some` with these:

```text
ranges halt answers unread inputs inline share thread line absorb uncalled fold share thread line embed inline
uncalled loads given unread wholes fold share ranges dead line absorb uncalled thread line loads checks gather dead
line absorb move uncalled inline move uncalled jumps move uncalled jumps move uncalled inputs share ranges dead thread
loads fold share dead absorb uncalled thread line frames fold given wholes once loads inputs fold share ranges line
checks gather checks dead inputs fold dead hoist ahead seek assured dead share hoist line charges dead uncalled
```

`./x boot` and [`lyr build`](../arch/x64/README.md#programs-of-lyr-build) use it. The line
`small` stands for others that [keep a module short](webassembly.md#a-program-that-stays-short),
see [wanted.lyr](wanted.lyr).

A line of the report has the pass, the function and how many values and
switches it changed. The last line has the cells before and after.

| Answer | Exit | Meaning |
| --- | --- | --- |
| The module or the report | 0 | |
| `D...`, `P...`, `G...` | 1 | The [refusal](#refusals) of the module |
| `malformed request` | 1 | The line does not start with `write`, `some` or `report`, or with [`wide`](groups.md#a-wide-request) or [`memo`](memo.md) in front of one of them, or it asks for `write` or `report` behind `memo` |
| `unknown pass` | 1 | A word names no pass |
| `unsupported size` | 1 | The request is [too much](#size-of-a-request). A report can have lines before it |

This tool asks for 15 MiB of memory, since the budget of a program grows with it. The boot gives it [more](groups.md#a-wide-request).

`lyr build` also hands in a log of [what earlier runs made of each function](memo.md), so
after an edit the passes only go over what is new. In a boot [several processes](crew.md) can
share the work for one module.

### Size of a request

A request has a price, and 72,000,000 is the most, or [32 times that](groups.md#a-wide-request). To read, check and print the module
costs 31 times its [work](#refusals), and 3 for each byte of start data. Each pass costs
6 to 40 times the work of the module at that moment, as `cost` in
[passes.lyr](passes.lyr) says. So any single pass fits for 1,000,000 units of work, the first
order above for 202,000 and `all` for 39,000. `move` [can cost more](tails.md#what-a-move-costs).

Consecutive local passes read, check and write each function once, and often
[go on with what the one before found](groups.md). Reports run one pass at a time and take
longer. See the [credits for small functions](reduction.md#request-size).

For a larger module write `some` in the place of `write`. The answer is the module if
all passes fit. Else it is the request for the passes that are left, with the
module behind it, and goes into the tool once more. The first line of such an answer is
a request such as the one below, and the bytes of the `.cw` module follow:

```text
some loads given fold share ranges dead line embed uncalled thread line loads embed ...
```

Most passes can [stop behind any function](groups.md#a-pass-in-several-requests).
If another one is too much alone, the answer is `unsupported size`, and the boot [leaves it
out](../../lyren/build/native_darwin.md#a-pass-that-is-too-much). If it is the first one of
`all` or `bare`, the answer has the names of their passes, so that the boot knows it.

### Bounds of numbers

The pass `ranges` keeps the [bounds of each number](bounds.md) and drops what they decide.

### Passes on calls

These passes change how functions call each other.

| Pass | What it does | Rows of the plan |
| --- | --- | --- |
| `inline` | Writes a function in the place of each call to it, if it has one block, at most 32 instructions, or 128 that are all literals and charges, without inputs also words made of them, no call, also none through a reference, and a `return` | [I1](../optimizations/program.md) |
| `given` | Drops an input of a function if every call gives it the same number or nobody reads it, and the function has no [reference](references.md#in-the-passes). It gets a literal instead | [I3](../optimizations/program.md) |
| `embed` | Writes a function with up to 20 blocks in the place of the calls to it, if it is light or [has few of them](embed.md). It may call others, but not itself, and no edge may lead back | [I1](../optimizations/program.md) |
| `spare` | The same as `embed` for a module that [has to stay short](embed.md#a-module-that-stays-short) | [I1](../optimizations/program.md) |
| `absorb`, `lighten` | Do what `embed` does, with [higher limits for a small module](embed.md#small-modules). Only `lanes` brings the second one | [I1](../optimizations/program.md) |
| `move` | Writes a function in the place of the only call or [tail call](tails.md) to it, if nothing else needs it, or of each tail call if it only returns what it gets | [C9](../optimizations/values.md) |
| `bring` | The same as `move`, but a function [with a loop](webassembly.md#a-loop-that-stays-a-function) can stay a function | [C9](../optimizations/values.md) |
| `jumps`, `loop` | `jumps` replaces a [triangular sum](reduction.md#triangular-sum) with its closed form and other self tail calls with jumps. `loop` makes a jump where [that pays in WebAssembly](tails.md#loops) | [C9](../optimizations/values.md) |
| `wholes` | Passes and returns [a word of 64 bits in one piece](wholes.md) where a function gets or gives its halves, and as an f64 where everybody wants a float | [I5](../optimizations/program.md) |
| `answers` | Puts a number behind each call of a function [that always returns it](answers.md), if the function itself has to keep the result | [I3](../optimizations/program.md) |
| `halt` | Ends a block with a `⊥` behind a check of the literal 0 and behind a call to a function that never comes back | [C2](../optimizations/values.md), [I6](../optimizations/program.md) |
| `unread` | Drops a result of a function if no call reads it, or if it is always the same number. Then each call gets a literal | [I3](../optimizations/program.md) |
| `uncalled` | Leaves out the functions that no export reaches through calls and [references](references.md#in-the-passes) | [I7](../optimizations/program.md) |
| `rank` | Puts the [functions with the most calls](webassembly.md#one-place-for-many-functions) in front if there are more than 120 | |

`inline` takes the bodies as they were before the pass, so another round is needed for a
function that became a leaf by it. A leaf calls nothing, so the calls never form a cycle
and no run needs more frames than before. The instructions keep their order, and a
division still traps where the call was.

`embed` ends the block of the call in front of what the function's first block decides.
What stands behind the call gets a new block, whose inputs are the results. The pass also
takes the bodies as they were before it. [Its page](embed.md) says how large the code gets.

The usual order [runs it four times](../../.x/bench/optimizer.md#a-row-with-two-ends--2026-12-26),
since more functions are light each time.

`given` counts an input that a function hands on as what its own callers give it, so a
number goes through chains and rings of calls. An export can get any input, and its inputs
stay. So do all in a module with more than 32,768. The calls and the functions only fit each
other after all of them have changed. So the verifier looks at the whole module then, and if
it refuses one function, all stay as they were. The report says `given refused` and the
place. The size of a region is often a sum of calls, so `all` runs this pass twice.

A number can also go through the memory. The `main` of a [lifted](../lift/README.md)
program stores where its free memory starts and calls the function that loads this
first. If `main` is the only export, each of the two runs once, and nothing comes
between the store and the load, then the loaded number is known. This makes the
address of the arena a literal in the whole program.

`halt` finds the functions in which no path leads to a `return`, or to a tail call of a
function that may come back. Such a path ends in a trap, turns in a loop for ever or
calls another function of this kind. The pass looks through the module at most four
times for those. A function that only calls itself for ever is not one of them, since
its tail call counts as one that may come back. Most of these functions write an error
and stop. What a caller has behind the call then needs no register and no way back into
the rest of its code, and `ranges` knows more behind the test in front of it. The
literal 0 has to stand in the block of the check. So `ranges` comes first, since it
writes one there for a test that always fails.

In the report `inline`, `embed`, `spare`, `absorb`, `lighten`, `move`, `bring`, `jumps` and `loop` count calls, `thread` counts edges, `once` loops, and `halt` the blocks that end earlier. `given` counts the inputs that
a function loses, its calls that give less and the load, and `unread` the same for results.
`answers` counts the numbers behind calls. `uncalled` reports 1 per function removed.
`too large` means a function would exceed 131,072 bytes of cells or 4,096 blocks,
or would not fit in the module. A pass can at most triple the module's size.

## Files

The [file guide](files.md) lists the modules and their build targets.

The [suites](../../tests/compiler/coda/graph/README.md) cover each code, both sides
of each limit and every interpreter, compiler and optimizer response.
