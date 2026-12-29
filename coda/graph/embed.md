# Which calls embed replaces

[`embed`](README.md#passes-on-calls) writes a function in the place of calls to it. The
bodies are those from before the pass, and [embed.lyr](embed.lyr) decides before it
changes any function.

A function has a weight: one for each block and for each instruction other than a
literal or a charge. It can go into its callers if it has up to 20 blocks and 120
instructions, weighs at most 40, does not call itself and has no edge that leads back.

| Weight | Its calls go |
| --- | --- |
| Up to 10 | Always. A call takes about as much |
| 11 to 40 | If weight times copies is at most 80 |

There are as many copies as calls, but one less if nobody needs the function itself
afterwards: no export, no tail call and no [reference](references.md). So a function
with a single call goes at any weight up to 40, since it only moves. Generated programs
consist of such functions, one for each arm and for each step of a fold. Those that are
heavier or have a loop wait for [`move`](tails.md#the-place-of-the-only-call).

A function that [needs a feature](features.md) counts for an eighth of its weight. Its numbers
are in vectors, and a call changes all registers for these. So each call would write them to
the frame and read them back, up to 16 for eight lanes. The solver of an engine for
[physics](../../lyren/examples/realworld/physics/README.md) had five such calls for two
bundles, and was slower with eight lanes than with four until they were gone.

A function that computes with floats counts for half of its weight for the same reason. The
machine keeps no float in a register over a call, so a loop with floats of its own writes
them to the frame around each one.

The last `absorb` of `all` comes once `loads`, `fold` and `dead` have cleaned up what the
others brought. A function that took another one with it can be light enough only then.

A tail call in the function becomes a call. It takes the frame that the function had, so
no run needs more frames.

The [usual order](README.md) runs `absorb` four times. Just before the first
`inline` after `fold` it uses the lower limits of `embed`. With `absorb` there too, the
[dictionary](../../tests/next/rules/evaluation/dictionary.lyr) and its
[twin](../../tests/next/rules/evaluation/dictionary_by_hand.lyr) gave programs
of the same length but different bytes on x86-64 Linux. The
[cost check](../../tests/next/rules/evaluation/transcript.txt) compares every byte.

## How large the code gets

All of these hold at once:

- A module grows by at most half of its [work](README.md#refusals). If all calls bring
  more than that, only the lightest functions go: all up to the greatest weight that
  fits together with the lighter ones. What goes with its last call counts as saved. The
  calls of one weight go together or not at all, so the order of the functions plays no
  part. A heavier function goes only if nobody needs it without its single call. It takes
  no room from the others then.
- The passes behind `embed` still have to fit. `given` is the dearest of them in the usual
  order that [cannot stop](groups.md#a-pass-in-several-requests) halfway, but for `frames`.
  With room for what `inline` brings in between, that makes 72,000,000 / 54 = 1,333,333 units
  of work. Only a module of more than 888,888 can meet this limit.
- A function gets at most 96 blocks this way. If its calls bring more, only the functions
  with the fewest blocks go: all up to the greatest number of blocks that fits together
  with the lower ones. One of a single block always fits, since it becomes a part of the
  block with the call. A lowerer keeps a
  [list of the values that each block needs](../machine/README.md), and without this limit
  a function of `lsp_check` had 55,530 entries where 12,288 fit.
- The calls of all functions bring at most three quarters of the work of the module
  before anything goes. The calls of a function that would bring more than is left stay.

Half as a limit for the module gave the fastest tools on 2026-12-26 for about the same
size. With a third, `lower` took 2 % more instructions than before the rule. With three
quarters, `link` had 37 % more bytes than before and was no faster.

## A module that stays short

`spare` is the same pass for a module that goes over a network, and `small` has it in the place of
`embed`. A function there has a cost instead of a weight, which also counts its literals and
charges, since they need bytes too:

- its weight and an eighth of its [work](README.md#refusals),
- less 6 for the call and what the function needs itself, and 3 for each input.

A function that costs up to 10 goes into all of its calls, and a dearer one if cost times copies
is at most 48.

That is the rule for a call in a loop. Any other one runs once for each time that its caller does,
and saves little time. So there the function gains only 3 for the call and 2 for each input, one
that calls others costs 8 more, and it needs a cost of at most 8 or a product of cost and copies
of at most 48. A function with a float or a vector among its inputs and results counts as in a loop, for
its caller would have to write all others to memory.

The module becomes WebAssembly and no lowerer sees it, so a function gets up to 128 blocks and not
96. `move` puts whole chains of functions into one before that, and the search in the map of `cd`
has 90 blocks then. With 96 there was no room for the 12 of the comparison of two keys, and that
program took 6 to 9 % longer. 22 programs have 0.1 % more bytes with 128.

## Small modules

`absorb` does the same with the limits for the weight, the blocks and the length of a
function four times as high, and the module may grow by three times its work, but to no more
than 120,000 units. So the more a module has, the less it grows. With two thirds of that it
grows by half, and for a larger one `absorb` is `embed`. The program of a user is that small,
and so are the lesser tools of this repository. Its loops call functions that the generator
wrote one for each arm, and a value of several words goes through the memory at each of these
calls.

A function always goes there up to a weight of 20 and not of 10. One that checks an index
and writes a field weighs 12.

A program with a large library, such as that for [regular
expressions](../../lyren/std/regex/design.md#what-the-compiler-does), is no small module.
`lighten` gives the weight of 20 and nothing else to those of 80,000 to 400,000 units, and
leaves all others as they are. Some tools would pass their
[limits](../../.x/tool_sizes.lyr) with it, so only `all lanes` and `bare lanes` have it,
behind each `absorb`.

It costs bytes in each such program. On 2026-12-29, 77 examples and probes without regular
expressions had 6 % more together, and some up to 39 %, and the probes hardly got
faster. The everyday cases of the [benchmark](../../.x/bench/regex/README.md) take about a
tenth less.

These are millions of instructions on x86-64 on 2026-12-28, for the programs of [Are We Fast
Yet](../../.x/bench/awfy/README.md) that change, and the bytes of all twelve. The first row is
the original order with five runs of `embed`. The other rows measured five runs
of `absorb`, before the change to keep the second pass as `embed`.

| Always up to | Most units | Times | `json` | `cd` | `havlak` | `queens` | `storage` | `towers` | Bytes |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 10 | | 1 | 626.2 | 932.6 | 1,474.0 | 973.2 | 4,743.2 | 1,159.2 | 279,692 |
| 20 | 120,000 | 4 | 517.1 | 871.2 | 1,251.9 | 884.0 | 4,220.8 | 933.1 | 446,374 |
| 10 | 120,000 | 4 | 504.5 | 819.1 | 1,355.6 | 884.0 | 4,259.0 | 933.1 | 447,714 |
| 28 | 120,000 | 4 | 517.0 | 871.2 | 1,251.8 | 884.0 | 4,216.1 | 933.1 | 478,391 |
| 20 | 80,000 | 4 | 518.4 | 932.6 | 1,231.2 | 884.0 | 4,220.8 | 933.1 | 402,859 |
| 20 | 160,000 | 4 | 517.1 | 821.3 | 1,335.9 | 884.0 | 4,220.8 | 933.1 | 464,242 |
| 20 | 120,000 | 2 | 553.6 | 840.6 | 1,216.8 | 884.8 | 4,485.5 | 1,011.5 | 357,320 |

No row is the best for each program. `cd` and `havlak` are the largest, so there the total
decides which weights go. With 160,000 all tools have 1.5 % more bytes than with 120,000, where
they have 1.7 % more than with `embed`. `filter` and `lower` take 10 % fewer instructions.

## A small change can move a whole weight

`lsp_check` and `next_generate` are so large that the second limit decides. They come as
[Wire v2](wire.md), whose literals are 8 % of the work of `next_generate` before the first
`embed`. With another limit they had these bytes on 2026-12-28, before `move` took more than
tail calls, and took so many million instructions for a program with a map:

| Most units of work | `lsp_check` | Instructions | `next_generate` | Instructions |
| --- | ---: | ---: | ---: | ---: |
| 1,285,714 | 1,070,640 | 14.18 | 1,277,981 | 12.05 |
| 1,309,090 | 1,080,368 | 14.13 | 1,298,293 | 12.01 |
| 1,333,333 | 1,087,792 | 14.14 | 1,237,135 | 11.20 |
| 1,358,490 | 1,106,856 | 14.03 | 1,236,039 | 11.28 |

With the last one `given` no longer fits for `next_generate`. The first one was the limit
until 2026-12-28, when `dead` and `move` could not stop. It left the first `embed` of
`next_generate` room for no weight at all, where the same module in the former JSON
format had room for all up to 5. A change of the sources moves a weight in or out in the same way, so a size can
jump by tens of thousands of bytes. [tool_sizes.lyr](../../.x/tool_sizes.lyr) leaves room for
that.

Two such steps were worse until 2026-12-27. `inline` could not stop, so a limit of 1,260,000
left it out and `lsp_check` took 10 % more instructions. And the calls of a function went
all together or not at all. Once those of `main` in `lsp_settle` brought more than 96
blocks, it no longer knew where its tables are, and neither did anything behind it.
