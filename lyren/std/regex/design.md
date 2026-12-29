# How a search works

[Using the library](README.md) · [The benchmark](../../../.x/bench/regex/README.md)

Three things decide this design.

- **The time has a bound.** That of `env.std.regex` grows as the text
  does, and its table has a limit. Each way to be faster gives up where it does not pay.
- **The checker sees every index.** The library has no code of the machine and no unsafe
  part. A fault in it can give a wrong answer, but cannot read beside a text.
- **The library counts towards the [nodes of each unit](../core.md#what-the-language-lacks)**
  that imports it. So one machine does all the work, where other libraries have four or five.

| File | What it does |
| --- | --- |
| [syntax](syntax.lyr), [classes](classes.lyr), [tree](tree.lyr) | Read an expression into a tree |
| [flow](flow.lyr), [code](code.lyr) | Make steps over bytes of it, and a class for each byte |
| [table](table.lyr), [states](states.lyr) | The machine, and where its words stand |
| [search](search.lyr), [sweep](sweep.lyr) | One match, and all of them |
| [groups](groups.lyr) | What the groups have found |
| [sieve_plan](sieve_plan.lyr), [sieve](sieve.lyr) | Skip the bytes at which no match can start |
| [traits](traits.lyr), [program](program.lyr), [trials](trials.lyr) | The engine that goes back |
| [pairs](pairs.lyr) | Two expressions together |

## The machine

A state is the list of the ways that are still open, the best one first. The machine makes
it when a text first leads there, as the lazy automata of RE2 and Rust do. After that a byte
costs one load for its class and one for the next state. Only the second one has to wait
for the byte before.

A state goes by the place of its row, and the four low bits of that place are *news*: all
ways began here, a match has ended, no way is left. So one test of the entry says whether
anything happened.

The machine never goes backward to find a start. The ways that began together with the
best one are the *leaders*, and the search keeps the offset of the last news that all ways
are new. A leader that ends a match began there. Where another way wins, as the `b` of
`abc|b` does in `abx`, a [trace](#groups) tells the start.

After 32,767 bytes the states in the first 12,000 words get entries for two classes at
once, if there are fewer than 32. An expression that is used once never pays for that.
At 520,000 words, or where the provider refuses more, the table starts anew. After a
refusal it does without those entries.

## All matches

A search per match can read the text again and again: `.*a|b` looks for an `a` behind each
`b`. So `fold`, `split` and `replace` have a mode of the machine that starts the next search
while better ways of the last one are still open, and that goes over the text once. Where
the start of a match is not known, one trace gives all matches up to the next place at which
all ways are new. They wait in a row, three slots each.

So a stretch of more than 256 bytes that needs a trace goes match by match instead, and so
does the rest of a text for which this machine has too many states. One rule bounds these
searches and those behind a sieve: together they may read the text once for each step of the
expression, and eight times more. Only a loop that looks ahead needs more than that, and
then the rest goes in one pass.

That loop has no branch on what it finds. It writes the news into a row, and they become
hits afterwards. And since one load waits for the one before, two machines take 256 bytes
each in the same turns. The second one guesses its first state. The right state and the
guess nearly always meet after a few bytes, and else one machine does that half again.

A loop of `next` or `after` cannot know that the text stays the same, so it can still take
a time that grows as the square of the text.

## Groups

A *traced* state keeps beside each entry how each way came about: from which way of the
state before, and past which groups. A trace goes forward through the match and writes down
the entries at which that tells something. Then it follows the one way that won back along
them. This is the automaton with several passes of [Borsotti and
Trafimovich](https://arxiv.org/abs/2206.01398), made while it runs. It needs no registers,
so a byte that passes no group costs what it costs in a search.

A full table takes these notes with it, and the trail grows only as the root of the text. In both
cases the trace keeps a copy of its state at that offset, and goes that part once more on
its way back.

`replace` needs no trace if all matches go one way, as in `(\d{4})-(\d\d)`.

## Sieves

A step that every match goes through is a *cut*. The bytes around one are a *window*, and
each place of it has a set. That finds the `@` of an address or the `ing` of `\w+ing` as it
finds a word, and `(?i)` or `\d` is no special case. [RE#](https://arxiv.org/abs/2407.20479)
has sets for that too. A sample of the text says which window and which places of it are
rare.

| Plan | What it does |
| --- | --- |
| `sifted` | Asks at three places for the bits that all bytes of the set share, for 32 offsets a turn |
| `shifted` | Asks for all sets with one word of bits, four bytes a turn, as the shift-or of [Hyperscan](https://www.usenix.org/conference/nsdi19/presentation/wang-xiang) does |
| `at_start`, `at_end` | Looks only where the text starts or ends |
| `plain` | The machine reads each byte |

From a window the search goes back over the bytes that can stand in front of it, and the
machine starts there. A window that is the whole expression needs no machine.

A sieve earns the bytes that it skips and pays for each start of the machine and for each
byte that this reads. Without credit the plan below it takes over, and `plain` lasts eight
times as long each time. So a text that is made to fool a sieve costs a constant factor.

## The engine that goes back

`env.std.regex.backtrack` has a row of words for its program and one for all that changes.
A *move* is what several steps do with a byte of one class, and a way that cannot take the
next byte never goes onto the pile.

A look back only tries the starts that the shortest and the longest match of its body allow.

A search stops now and then and goes on where it was, so each step counts once. One that
takes more steps for a byte than its forks account for gets two bits for each fork and
offset, for twice the offsets that it has seen: a way from here has failed, or it has led to the end of its look. That is
the memory of [Fujinami and Hasuo](https://arxiv.org/abs/2401.12639), and with it `(a|a)*b`
takes a time that grows as the text does. An expression that does not need it never pays
for it. There is none for an expression with a reference, within a look back, for a look
in an expression with a loop that can take no byte, or where the provider refuses it.

So the steps stay. [Matching with references](https://arxiv.org/abs/2605.07289) is not known
to have a fast way, and that of [JavaScript](https://arxiv.org/abs/2603.26139) with its
looks is PSPACE-complete.

## What the compiler does

The first sieve is a plain loop over three slices. The pass
[`sift`](../../../coda/graph/vectors.md#loops-that-look-for-a-place) gives it vectors, and
[`lighten`](../../../coda/graph/embed.md#small-modules) puts the small functions that check
an index into their callers. A target without vectors runs the same loop byte by byte.

## What is not there

- **A machine that goes backward.** Where most starts need a trace and there are many
  states, that of the engine before was better. `a[ab]{10}c|z` on random letters takes three times
  as long here. With 11 and 12 letters only this table fills up, and it takes 35 to 55 times
  as long. From 13 on both do, and it takes twice as long. `whole` went backward too. So
  `.*a.{16}` takes hundreds of times as long there now, and `.{16}a.*` that much less.
- **Code for one expression.** `comptime` cannot make a `regex`, which owns a vec. Such code
  would pay on short texts. Written by hand in Lyren it was 2.2 times as fast as this engine
  on `checks/identifier` and 6.3 times on `checks/instant`, but 0.8 times on `tokens/words`.
- **Teddy**, the sieve of Hyperscan and Rust for several words. It needs a shuffle of bytes
  by a vector, which Coda does not have. `search/names` and `search/dna` show what that costs.
- **Looks without going back**, as [Barrière and Pit-Claudel](https://arxiv.org/abs/2311.17620)
  have them. That takes a pass over the whole text for each look, and one more engine.
- Two probes instead of three, and three machines in a sweep instead of two. Neither was faster.
