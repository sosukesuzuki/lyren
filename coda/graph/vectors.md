# Vectors

[Coda graphs](README.md)

The type `v128` has 128 bits. An operation says how it divides them into lanes. This is the
part of the step [F5](../.x/spec/vectors.md) that the package has: the verifier, the
interpreter, the passes, the [compilers for WebAssembly](#in-webassembly) and the lowerers
for [x86-64 and aarch64](#on-x86-64-and-aarch64) know it. The [other lowerers](#the-other-tools) do not yet.

```text
coda 2 {
  memory 1
  export @sum
  @sum(%0: i32, %1: f32) → f32 {
  ^0:
    %2 := ld128 [%0]
    %3 := splat.f32 %1
    %4 := vmul.f32 %2, %3
    %5 := shuffle [8, 9, 10, 11, 12, 13, 14, 15, 0, 1, 2, 3, 4, 5, 6, 7], %4, %4
    %6 := vadd.f32 %4, %5
    %7 := lane.f32 %6[0]
    %8 := lane.f32 %6[1]
    %9 := %7 +. %8
    ← %9
  }
}
```

It multiplies the four numbers at an address by one factor and adds the products.

## Instructions

L is a shape. `v`, `w` and `m` have the type `v128`.

| Shape | Lanes | A lane as one value |
| --- | ---: | --- |
| `i8`, `i16`, `i32` | 16, 8, 4 | An `i32`. Those of 8 and 16 bits come with zeros above them, and only their low bits count on the way in |
| `i64` | 2 | An `i64` |
| `f32`, `f64` | 4, 2 | An `f32` or an `f64` |

Lane 0 has the lowest bits, and in memory the lowest address. A mask is a vector whose lanes
have only ones or only zeros. It has no type of its own.

| Instruction | Result | L |
| --- | --- | --- |
| `v128(a, b, c, d)` | The vector with these 32 bits each, the lowest first. It is a literal | |
| `splat.L a` | a in every lane | All |
| `lane.L v[k]` | Lane k as one value | All |
| `set_lane.L v[k], a` | v with a in lane k | All |
| `shuffle [k, ...], v, w` | Byte i is byte k of v and w, those of w behind those of v. There are sixteen k, from 0 to 31 | |
| `vadd.L v, w`, `vsub`, `vmul` | In each lane as `+` or `+.` and so on | All |
| `vdiv.L v, w`, `vsqrt.L v` | In each lane as `÷.` or `√` | Floats |
| `vfmin.L v, w` | In each lane that of w if it is less than that of v, or else that of v | Floats |
| `vfmax.L v, w` | In each lane that of w if that of v is less than it, or else that of v | Floats |
| `vand v, w`, `vor`, `vxor` | The operation on each bit | |
| `vshl.L v, b`, `vshr_u`, `vshr_s` | All lanes shifted by the `i32` b modulo their width | Words |
| `veq.L v, w`, `vlt_u`, `vlt_s` | A mask, as `=` and so on | Words |
| `vfeq.L v, w`, `vflt`, `vfle` | A mask, as `=.` and so on. A NaN gives zeros | Floats |
| `vselect m, v, w` | Each bit from v where m has a 1, else from w | |
| `vbits.L v` | An `i32` whose bit i is the highest one of lane i | All |

| Action | Inputs | Result and effect |
| --- | --- | --- |
| `%r := ld128 [a]` | An address | The vector of sixteen bytes from there on. Any address in the memory will do |
| `st128 [a], v` | An address and a vector | No result. Writes the sixteen bytes |

- Each lane has the bits that the [scalar form](README.md#instructions) gives, also those of a
  [NaN](floats.md#instructions). So all tools give the same answer.
- `vfmin` and `vfmax` are a comparison and a choice, so they make no NaN. If one of the two is
  a NaN, or if they are 0 and -0, the lane is that of v with all its bits. The minimum of IEEE
  754 is another operation.
- Only `ld128` and `st128` can trap.

A function can take and give vectors, and so can a block and a
[reference](references.md). An export cannot, and nor can an [import](imports.md), since
JavaScript and a component have no value for one. A shape that an operation does not have is
T4, and so is an import with a vector. The other refusals are

| Code | Reason |
| --- | --- |
| T5 | The number of a lane or a byte that no vector has. In a `.cw` module it is D6, as is a shape |
| G2 | A vector where a word is required, or the other way round |
| G13 | An export with a vector among its inputs or results, as `G13@exports.NAME` |

## In the interpreter

A value has eight bytes in a frame. The upper half of a vector stands at the same place
behind the end of the frames. So a module with vectors gets six pages less of
[memory](README.md#run-a-module), which leaves it 210. [vectors.lyr](vectors.lyr) takes each
operation apart into the scalar ones of [number.lyr](number.lyr) and
[floats.lyr](floats.lyr), and it counts for more [steps](README.md#run-a-module):

| Transition | Steps |
| --- | --- |
| A `v128` literal, `ld128`, `st128` | 1 |
| `splat`, `lane`, `set_lane` | 2 |
| `shuffle` | 5 |
| `vand`, `vor`, `vxor` | 9 |
| `vselect` | 13 |
| `vdiv`, `vsqrt` | 1 and 9 for each lane |
| All others | 1 and 3 for each lane |

## In the passes

`share` keeps the first of two equal operations, where the shape, the lane and the bytes of a
shuffle are a part of the name. `dead` drops one that nothing uses. No pass computes with
vectors or moves one out of a loop. A function with vectors can be inlined like any other.
Only [`abreast`](#loops-in-lanes), [`across`](#loops-around-others) and
[`sift`](#loops-that-look-for-a-place) make some.

### Loops in lanes

[abreast.lyr](abreast.lyr) looks for loops that do the same with one number after another:

```text
block 1 (i)      switch i < n               0: the way out, else block 2
block 2 ()       x = ld32 (from + 4 * i);  y = c ×. x
                 st32 (to + 4 * i) y;     jump 1 (i + 1)
```

[lanewise.lyr](lanewise.lyr) writes four new blocks behind those of the function. The old loop
takes the last rounds, and all if one of the first two says no.

If the [entry distance](checks.md#short-loops) rules out the first test,
`abreast` leaves the loop alone. In `i < n` no starting value of `i` can
give more than `n` rounds. A limit of `n & 7` rules out eight rounds even
with no other information about `n`. Equality with the minimum still admits
the loop.

| Block | What it does |
| --- | --- |
| First | Asks for at least 8 rounds, and one more for each two tests in the second |
| Second | Asks whether the accesses stay apart, and puts what all rounds share into vectors |
| Head | Asks whether a vector of rounds is left |
| Turn | The block of the loop with `ld128`, `vmul` and so on |

- The loop has two blocks, and the first one only counts, as for
  [`ahead`](checks.md#checks-in-front-of-a-loop), which comes before this pass and takes the
  tests out of the loop. Each input of the first block changes by a literal. So a sum over
  the rounds stays as it is: the order of the additions counts for floats.
- All accesses are `ld32` and `st32`, or all are `ld64` and `st64`, and each address
  goes on by just that width. Between them stand `+.`, `-.`, `×.`, `÷.`, `√`,
  `bits` and `fbits`, or on words `+`, `-`, `×`, `&`, `|` and `⊕`, but no
  `×` of `i64`.
- The new blocks skip scalar work in the header and body. An integer division or
  remainder in either block keeps the loop scalar, even if nobody uses its result.
- With 65,536 pages an address can wrap from the last word to zero. The scalar
  accesses can both succeed there, but a single vector access would trap.
  `abreast` leaves loops in a memory of that size alone.
- In lanes, an access of one round comes before the earlier ones of the next rounds. If one
  of both writes, the second block asks whether the later one in the loop is less than sixteen
  bytes above the earlier one. Keep one [affine form](bounds.md#scalar-evolution)
  per address. Equal bases and scales give the distance modulo 2^32.
  When a single jump enters the loop, substitute the incoming expressions
  for header inputs. Since every stream advances by the same width, the
  distance on the first turn holds on every turn. A switch can supply
  different inputs on two edges from one predecessor. Keep the original
  forms in that case. A gap of 1 through 15 bytes in the direction at risk
  keeps the loop scalar. Check both directions if both orders are possible.
  At a gap of zero each pair touches the same word within a round and
  disjoint words across rounds. The [writer](lanewise.lyr) emits stores
  in order before the next load or the end of the round, so the same
  lane still sees the last write. A gap of 16 also needs no test.

  Use [entry arcs](checks.md#short-loops) to rule out each order
  separately. Let x range over a..b and y over c..d, in increasing
  order modulo 2^32 even when b < a or d < c. Keep both strides.
  A full arc can have lost its stride. In that case
  allow every gap at this stage.

  Suppose y is on the wider arc. For y to follow x by h in 1..15,
  `y - a = h + (x - a)` must lie in `1..(15 + b - a)`. Test the
  progression from c - a through d - a. If x is on the wider arc,
  use `d - x = h + (d - y)` instead. Its progression runs from
  d - b through d - a. When the narrower arc is a point or has
  stride at most 15 the targets cover the entire window. See
  [independent strides](../../tests/compiler/coda/graph/loops.md#independent-strides).

  Otherwise let n be the narrower stride and w its width. Subtract
  one from the wider progression. The targets now run from j·n to
  j·n + 14 for j·n in 0..w. Clip to 0..(w + 14), saturating at the
  largest word. A wrapped tail is already in 0..14. Within this
  interval ask whether any remainder modulo n is below 15.

  [Split](affine_gaps.lyr) the shifted progression at zero. In the
  low part the first word is the last word modulo the stride. In
  each part reduce the first word and stride modulo n to r and t.
  The last reduced term L = r + count·t still fits in a word.
  Test r. Later remainders can improve only when a multiple j·n
  is crossed. The first remainder there is `(L - j*n) % t`.

  For q = floor(L/n) crossings, visit them in reverse. Their
  remainders form a new progression modulo t with first term
  `(L % n) % t` and stride `n % t`. Its last term before reduction
  is below q·t, at most L. Stop when there is no crossing or t
  is at most 15. The moduli decrease as in Euclid's algorithm.
  See [finite strides](../../tests/compiler/coda/graph/dependences.md#finite-strides).

  When the [difference](affine.lyr) has at most one variable, bound
  it directly too. Subtract scales and offsets modulo 2^32 before
  taking bounds. In [these examples](../../tests/compiler/coda/graph/loops.md#relative-gaps)
  the individual ranges overlap even when both orders are safe.
  Express each stream in terms of the index into its base's
  [entry progression](checks.md#short-loops). The arc and stride
  must describe the same progression. When subtracting two such
  expressions only recover the index range. Applying the stride
  a second time could skip a hazard. See [masked bases](../../tests/compiler/coda/graph/loops.md#masked-bases)
  and [address steps](../../tests/compiler/coda/graph/loops.md#address-steps).

  Keep the stride of the difference while the scaled width fits.
  Both ends of the resulting arc are members of the progression.
  If the first misses 1..15, the arc must reach 1 for a later hit.
  Count back from the last member in whole strides. The first member
  at or above 1 then lies `(last - 1) % stride` bytes above 1. Test
  that remainder against 15. For the reverse order start at `-last`
  and finish at `-first` with the same stride.
  See [strided gaps](../../tests/compiler/coda/graph/loops.md#strided-gaps).

  When the arc covers all words, keep the original `p + m*i` with
  i in 0..width. Ask [which offsets occur](affine_gaps.lyr) in each
  direction. Shift the target to 0..14. If m is even, all terms
  have the same low bit r. Remove that bit and halve the modulus.
  The target now ends at `floor((14 - r) / 2)`. At each such step
  reject the order if r exceeds the current upper bound.

  For an odd step, each target has a unique index modulo the reduced
  period. Multiply the distance to the first target by the [inverse](bounds.lyr)
  of the step. Add that inverse for each successive target. A target
  occurs if its least nonnegative index is at most width. This takes
  at most 15 probes per order regardless of the number of wraps.
  Use the full arc for containment and for two independent bases.
  See [wrapped gaps](../../tests/compiler/coda/graph/loops.md#wrapped-gaps).

  Save two words per stream in the 128 bytes that the writer later
  uses for 32 pending stores. All pairs are settled before the first
  store waits. See [bounded addresses](../../tests/compiler/coda/graph/loops.md#bounded-addresses).

  Even a variable gap can miss the whole interval. Shift the distances
  at risk to start at zero with the same bias as the generated test.
  For one order subtract 1 and compare with 14. For both orders add 15
  and compare with 30. Take the [residue](bit_facts.lyr) of this shifted
  gap modulo the greatest power of two dividing both scales. For a
  common base subtract the scales first. With no variable term the
  shifted gap itself gives both bounds.

  Save a second form of each incoming address when collecting streams.
  [Project](affine.lyr) its tag at the actual address scale, before
  multiplying by the input stride. Sixteen ten-byte forms fit in the
  space that [across](across.lyr) uses for latches in a separate pass.
  First subtract the original forms. If two terms remain, try the
  projected forms and accept only a constant gap. It needs no index.
  This keeps a common factor such as `x & 127` in `cyclic_wide`, where
  just one of the two products drops the mask. See
  [scaled starts](../../tests/compiler/coda/graph/dependences.md#scaled-starts).

  For an AND, OR or XOR base, use the [bits of both operands](checks.md#short-loops)
  to refine the [progression](bit_facts.lyr). For instance `(x & 28) | 1`
  has masks (1, 29), so the base advances in steps of four. See
  [nested masks](../../tests/compiler/coda/graph/dependences.md#nested-masks).
  Let the progression be
  `r + t*j`. A term `m*base + p` now starts at `m*r + p` and steps
  by `m*t`. This holds modulo 2^32 even if the scale wraps. For a
  shared base subtracting the scales before this substitution gives
  the same result. [Scalar differences](evolution.lyr) do that.
  Use the new coefficients for sharing tests but keep the original
  value numbers. Two bases with the same low bits can still differ.

  For example, addresses `4*x` and `20*x` give a gap of `16*x`. With
  either bias the least possible word is 15. It clears the one-way
  test. With both orders, 15 means equal starts and the next possible
  word is at least 31. No test is needed in either case.

  For both orders with a smaller minimum, allow equal starts in the
  generated test only if 15 is possible. All the fixed low bits must
  be ones, so the maximum must be 2^32 - 1. Conversely, a minimum
  below 15 with all those bits set fixes at most three bits, and 15
  has all three set. Thus a multiple of 8 passes the residue test
  for equality. A gap of `17 + 32*(x-y)` can give -15 but cannot
  give zero.

  If the residue admits equality, test the actual range of indices.
  For one term `p + m*i`, zero is possible at i = 0 when p is zero.
  Otherwise find the first [landing](bounds.lyr) of m·i at −p and
  compare the index with the upper bound. For independent terms
  [use both strides](affine_gaps.lyr) again, adding one to the gap
  and testing just 1. Each target now has length one. A full arc
  still admits equality here. See [equal starts](../../tests/compiler/coda/graph/dependences.md#equal-starts).

  A test can also fail on every entry. Check the arc of the difference
  and the two individual arcs separately. If either proof puts every
  shifted gap in 0..cap, keep the scalar loop alone. For two orders
  rule out zero first. To test containment,
  subtract cap from the shifted gaps. The complement becomes
  1..(2^32 - 1 - cap). Here [confined](bounds.lyr) allows every byte
  in both arcs. Start with the largest reverse distance and subtract
  each width separately since their sum can need 33 bits. For a
  reverse order, negate the relative arc and exchange its endpoints.
  See [unavoidable dependences](../../tests/compiler/coda/graph/loops.md#unavoidable-dependences).

  Two remaining pairs can need the same test. For loads from `x`
  and `x + 64` followed by stores to `y` and `y + 64`, four pairs
  give just three distances, `y - x` and that word plus or minus 64.
  Subtract the offsets and collect coefficients of each base modulo
  2^32. Sort the two bases by value number, keeping the sign of each
  coefficient.

  Keep the first pair for each distance up to sign. If another pair
  needs the opposite direction, check both orders on that first pair.
  The unsafe distances for the two single tests on `d` and `-d` are
  exactly 1 through 15 and -15 through -1. Both allow zero. Remember
  whether zero is possible even for a single test, where it shifts to
  2^32 - 1, so a later pair can use that fact. With only two streams
  a single order cannot acquire another one. Skip the equality query.

  A [hash table](abreast.lyr) in the last 64 bytes of the shared
  scratch space narrows the search. A linear combination of the two
  coefficients and the offset changes sign when the pair is reversed.
  Take the smaller of the word and its negative before mixing in the
  base numbers. Compare both bases, both coefficients and the whole
  offset before sharing. The coefficients and offset must all agree
  or all be negated. Even after 40 tests a matching pair still fits.
  The next distinct test keeps the loop scalar. Count only tests
  actually emitted when deciding how many turns make a vector loop
  worthwhile.
- A store waits until the next load or the end of the block, so that
  [one test](#one-nan) finds a NaN in all of them. Each lane gets the bits that the round
  would have written.
- A run that traps may have written less or more than before. It ends there, and no export
  runs any more.

No lane reads or writes what its round did not. This pass and the next one are not among those
of `all`, since [some lowerers](#the-other-tools) refuse vectors. A producer that knows better writes
`all lanes` or `bare lanes`, as `lyr` does for x86-64 and aarch64 and for components.

When [copying a loop](fast.lyr), `ahead`, `abreast` and `across` give new numbers
only to its own inputs and results. The next loop can read those same values from
outside. Clear the table once for the function, then [forget](rings.lyr) the values
of the previous loop while its list of blocks is still available. The first value of
the next block in module order bounds each slice. At the last block the function's
value count does. The [lane analysis](alike.lyr) uses the same slices for its kinds.
The vector loop must also forget addresses computed for the first round before
writing code that will run on every round.

### Loops around others

A sum over floats keeps its order, so the rounds of its own loop cannot share lanes. The
rounds of the loop around it can, if each makes one number. [across.lyr](across.lyr) looks
for such loops, as in a convolution:

```text
for j below n    s = 0
  for k below m  x = 0;  if j + k < room then x = ld32 (from + 4 * (j + k))
                 s = s + x * weight k
                 if j < end then st32 (to + 4 * j) s
```

[crosswise.lyr](crosswise.lyr) writes the blocks of the loop again behind those of the
function, and they run once for two or four values of j. [alike.lyr](alike.lyr) finds out what
each value is from lane to lane:

| Value | In lanes | A switch over it |
| --- | --- | --- |
| The same, as k and `weight k` | One number. A `splat` makes a vector where one is needed | Goes one way for all |
| One that goes up by a literal, as j + k | The number of the first lane | Asks for the first lane and the last. If not both are below the limit, the old loop starts this round again |
| A vector, as x and s | `ld128`, `vadd` and so on | Chooses with `vselect`, if both ways only lead to one block |

- A round can start again because it has written nothing yet: behind a store only jumps lead
  to the end of the round.
- Each address is the start of a range and the width of the accesses times a number, and a
  switch on the way asks whether that number is below the length of the range. So the ranges
  are known in front of the loop. The first new block asks whether each ends in the memory
  and whether one with a store overlaps another. If so, the old loop does it all.
- All accesses to a range with a store have the same address in a round.
- The inputs of the first block change by literals. All other rules are those of the loops
  above. A loop has at most 200 blocks and 12 ranges.

If one loop of this shape is inside of another, only the inner one gets new blocks.

A `chk`, a call or any other action in the loop keeps it as it is. A program that comes
through [lift](../lift/README.md) has a `chk` in front of each access, and `ahead` takes
those out only later. So this pass finds the loops of modules from next_coda, and `abreast`
those of both.

### Loops that look for a place

`sift` is for a loop that reads some bytes in each turn and goes on until they fit, such as
`((x and a) xor c) or ((y and b) xor d)` being 0. [sift.lyr](sift.lyr) finds these loops
and [sixteen.lyr](sixteen.lyr) writes four blocks in front of each, which ask two vectors
of sixteen bytes a turn. As with [`seek`](reduction.md#a-byte-that-a-loop-looks-for) the
old loop stays. It starts at the first place that may fit, so it takes the turn that
leaves or traps, and a vector that is wrong about a place only costs time.

- The only input of the first block grows by one, and each address with it.
- The loop writes nothing and calls nothing. A `leave` gives back what an `enter` took.
- A test is made of sums, differences and operations on bits, of the loaded bytes and of
  values that stay the same. Their low bytes depend on low bytes alone, so where these
  differ the whole words do.
- The vectors need 32 turns that pass all limits, and each of their bytes has to be in the
  memory. The first new block asks both, and else the old loop does it all.
- The vectors take slots, and the new blocks have lists of live values. So a function stays
  as it is if the bound of [pressure.lyr](pressure.lyr) is 100 or more, or more than 8,000
  when multiplied by its blocks. That bound counts each value that another block reads.

With this pass the sources of `optimize` are within a few hundred bytes of their
[limit](../../lyren/build/README.md) of 1,600,000.

## In WebAssembly

Nearly every operation has an instruction that does the same. These need several:

| Operation | Written as |
| --- | --- |
| `vmul` of `i8` | Two products of `i16x8` and the lower bytes of both |
| `vlt_u` of `i64` | `i64x2.lt_s` with the highest bit of both turned |

The module needs an engine with [128-bit SIMD](https://webassembly.github.io/spec/core/),
which all browsers, Node.js and Wasmtime have. It uses no relaxed instruction.

### One NaN

An engine can choose the bits of a NaN that arithmetic makes, x86-64 has another one than
Coda, and an operation on a vector costs as much as the comparison and the choice behind it
that put the NaN right. So [nans.lyr](nans.lyr) looks for where it matters, for WebAssembly
and for x86-64. The bits of a NaN can be seen only by

- an `st128` or a `bits`,
- a `return`, a call and what leaves for a reference or an import,
- `vand`, `vor`, `vxor`, `vbits`, `vshl` and the others on words, unless the input is a mask,
- a shuffle or a choice whose result reaches one of these.

Arithmetic, a comparison and `f2s` see only that it is a NaN. A result that reaches none of
the above keeps what the engine made. One that does is put right where it is made, also if
it gets there through moves or a block. The input of a block is put right before the use
instead, so that a loop does not do it in each round. That needs a NaN that arithmetic has
made on every way there, since one from the memory may have other bits that count. A number
alone and a lane follow the same rule.

In WebAssembly a choice behind each vector would cost more than its arithmetic, since the next
operation waits for it. There a vector that has to be put right waits until an instruction
reads its bits or the block ends. Then one test asks whether any lane of up to eight such
vectors differs from itself, and only a branch behind it has the choices. So a loop that
computes first and stores then has one test a round. The [tables](slots.lyr) forget a vector
whose local gets another value, since nobody can read it any more.

## On x86-64 and aarch64

`//coda/targets:x64_linux` keeps a vector in one of 14 registers `xmm` or in a slot of 16
bytes, and floats live in the same registers. It takes no more than SSE2, which each
processor of this kind has. The [lowerer](../arch/x64/README.md#floats-and-vectors) says
which operations need more than one instruction. Among them are a shuffle that moves single
bytes, and products and comparisons of `i64`.

The lowerers for aarch64, on macOS, on Linux and for C, have
[21 registers](../arch/aarch64/README.md#floats-and-vectors) for both and take the vectors
that each such processor has. There most operations are one instruction, and no NaN needs a
repair.

In a function that [needs AVX2](features.md) the lowerer for x86-64 puts two vectors into one
register of 256 bits and does with [one instruction](../arch/x64/README.md#avx2) what the
module does with two.

## The other tools

| Tool | Answer |
| --- | --- |
| The lowerer for a board, and those for riscv64, loongarch64, ppc64le and s390x | `unsupported vector` for a module that names `v128` or has an operation on vectors, also in a function that nothing calls |
| `narrow` | The same |

They ask [kinds.lyr](kinds.lyr) behind the verifier. Whoever teaches a lowerer vectors drops
that question there, names the registers for them in its `bank`, and gives the form
`words.on_vectors` an answer in its code. The
[proposal](../.x/spec/vectors.md#5-lowering) says what is planned for the others.

## What is not there

- Types for vectors of 256 and 512 bits. A producer takes two or four `v128`, as
  [Lyren](../../lyren/coda/README.md#vectors-of-lanes) does for `simd f32 8` and
  `simd f32 16`, and each operation on them is so many instructions, or half as many with AVX2.
- `fma`, conversions between lanes of words and floats, sums that saturate, and the sum of
  all lanes. A producer writes them with `lane` and `set_lane`.
