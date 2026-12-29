# Searches with an expression

[regex.lyr](regex.lyr) · [backtrack.lyr](backtrack.lyr) · [together.lyr](together.lyr) ·
[Design](design.md) · [Standard library](../README.md)

`env.std.regex` finds in a text what an expression describes, takes the parts of it out and
puts something else in their place. `find` and `matches` of a [text](../next/text.md) make a
smaller program where they can say it.

```text
$ cat dates.lyr
let env.core.effect.(log)
let env.core.mem.(arena, mut)
let env.core.option.(none, some)
let env.core.text.(str, string)
let env.std.(regex, regex.(hit, regex), text.builder)

let r := arena 1000000

let main :=
  | () -> (
    let date := mut (regex.parse_in r raw "(\d{4})-(?<month>\d\d)-(\d\d)");
    let text := "from 2026-12-24 to 2027-01-06";
    let days := regex.fold (told text) "" text date;
    log "days:${days}";
    match regex.first text date with
      | none   -> log "no day"
      | some x -> (
        let groups := regex.groups_of x text date;
        match regex.group 2 groups with
          | some at -> log "the first one is in month ${regex.part at text}"
          | none    -> ()
      );
    let page := mut (builder.empty_in r);
    regex.replace "$3.$<month>.$1" text date page;
    log (builder.view page)
  )

let told : str -> string -> hit -> string :=
  | text line x -> "${line} ${regex.part x text}"
$ lyr run dates.lyr
days: 2026-12-24 2027-01-06
the first one is in month 12
from 24.12.2026 to 06.01.2027
value ()
```

A program reads an expression once with `parse_in` and searches many texts with it. `x` is
that expression. It is on loan with `mut`, since it [keeps what it learns](#how-it-searches).
A `hit` has the offset `from` at which a match starts and the offset `to` behind it.

| Function | Answer |
| --- | --- |
| `parse_in r form` | The expression, whose storage comes from the provider `r`. It fails with a `problem` if the text is none |
| `message why` | What is wrong and at which offset, in a few words |
| `first text x` | `some` hit for the first match, or `none` |
| `next at text x` | The same for the first one that starts at an offset or behind it. What stands in front of the offset still counts for `^` and `\b` |
| `after hit text x` | The next one behind a hit |
| `here at text x` | The match that starts at this offset, or `none` if another one comes first or the offset is within a character |
| `occurs text x` | Whether there is a match |
| `whole text x` | Whether the whole text can be a match |
| `fold step start text x` | `start` with each hit taken in by `step`, from the first one on |
| `split step start text x` | The same with the parts of the text between the matches |
| `part hit text` | What a match or a group has found |
| `captured text x` | What the groups of the first match have found, as a list of texts, or `none` without a match. A group that took no part gives `""` |
| `groups_of hit text x` | The groups of a match, for `group` |
| `group n groups` | `some` hit for the group with this number, or `none` if it took no part. Group 0 is the match |
| `count x`, `number_of name x` | How many groups there are, and which one has a name |
| `replace form text x page` | Adds the text to a [builder](../next/builder.md) with `form` in place of each match. `$1` stands for what group 1 has found, `$<name>` for the group with this name and `$$` for a dollar |
| `escape text page` | Adds the expression that matches this text alone |

- **The first match.** Of all matches the one counts that starts first. Of those that start
  there it is the one that comes from trying one way after another: in `a|ab` the first way
  wins, and `a*?` takes as little as it can. `whole` alone also takes a later way.
- **Empty matches.** `after` goes on one character behind an empty match, and an empty one
  right at the end of the match before does not count. So `x*` finds three places in `axb`:
  the start, the `x` and the end. `split` cuts nothing at an empty match at the start or the
  end of the text. All other `n` matches make `n + 1` parts.
- **Groups cost more than the match.** So they are a question of their own. The answer is a
  loan of `x`, and no other search goes on [while it is in
  use](../../../tests/next/regex/kept.lyr). A hit that is no match of this text gives
  `none` for every group.
- **Characters.** A text is UTF-8, and `.` and a class take a whole character. Offsets are
  bytes. No match starts or ends within a character.
- **Refused storage.** Each search may need some, and fails with `oom` where the provider
  refuses. The expression [still answers](../../../tests/next/regex/storage.lyr) what needs
  no more than it has.

## What an expression can say

| Form | Matches |
| --- | --- |
| `abc`, `.` | These characters, any character but a line feed |
| `[a-z_]`, `[^a-z]`, `[[:alpha:]]` | A character of a class, or any other one |
| `\d`, `\w`, `\s`, `\D`, `\W`, `\S` | A digit, a letter or digit or `_`, a space, and any other one. All below 128 |
| `x*`, `x+`, `x?`, `x{2}`, `x{2,}`, `x{2,5}` | `x` as often as it can come. A `?` behind it prefers to take less. A count goes up to 1000 |
| `xy`, `x\|y` | `x` and then `y`, `x` or else `y` |
| `(x)`, `(?<name>x)`, `(?:x)` | A group with a number, one with a name too, one without both |
| `^`, `$`, `\A`, `\z` | The start and the end of the text |
| `\b`, `\B` | The edge of a word, any other place |
| `(?i)`, `(?m)`, `(?s)` | From here on letters below 128 match in both cases, `^` and `$` match at each line, `.` matches a line feed. `(?-i)` ends it, and `(?i:x)` holds for the group |
| `\n`, `\t`, `\x41`, `\x{1f600}`, `\.` | One character |

These are forms of the package `regexp` of Go with the same answers, also for the groups.
Go reads some more, which are a `problem` here: numbers of base 8, `\p{Greek}`,
`[[:^alpha:]]`, `[[:word:]]`, `(?U)` and `\Q` to `\E`, for which there is `escape`. The
`(?i)` of Go also knows the two cases of `é`, and this one does not.

Looks and references, such as `(?=x)` and `\1`, are a `problem` too, since they take more than one pass, and
[another engine](#looks-and-references) has them. Groups lie at most 64 deep in one
another, because each takes room on the [stack](../../build/next.md) of calls. An
expression has at most 65,536 steps: one for each byte of a character that it takes, each
edge and each choice, where `x{3}` has those of `x` three times.

## Looks and references

`env.std.regex.backtrack` tries one way after the other and goes back where a way ends. It
takes all the forms above and these:

| Form | Matches |
| --- | --- |
| `(?=x)`, `(?!x)` | The place in front of an `x`, any other place |
| `(?<=x)`, `(?<!x)` | The place behind an `x`, any other place. `x` can have any length |
| `\1`, `\k<name>` | What this group has found, once more. The group has to end in front of it. If it took no part, nothing matches |

A search [remembers](design.md#the-engine-that-goes-back) the ways that have failed, but
the time has no bound that a program could rely on: `(a|a)*\1b` takes twice as long for
each `a` more. So a program says how many steps a search may take. If they do not do,
the search fails with `out_of_steps`, which never means that there is no match. No
function of `env.std.regex` goes over to this engine by itself. Who wants it writes its
name.

```text
$ cat twice.lyr
let env.core.(
  effect.(attempt, log),
  mem.(arena, mut),
  result.(err, ok),
)
let env.std.(
  io.(println),
  regex.backtrack,
  regex.backtrack.(out_of_steps),
  text.builder,
)

let r := arena 1000000

let main :=
  | () -> (
    let twice := mut (backtrack.parse_in r raw "\b(\w+) \1\b");
    let page  := mut (builder.empty_in r);
    let text  := "it was the the best of of times";
    let made  := with (attempt out_of_steps) (
      backtrack.replace 100000 "$1" text twice page
    );
    match made with
      | ok _  -> println (builder.view page)
      | err _ -> println "this takes too long"
  )
$ lyr run twice.lyr
it was the best of times
value ()
```

The functions have the names of those above and take the steps first: `first steps text x`,
`next steps at text x`, `after steps hit text x`, `whole steps text x`, `occurs steps text
x`, and `fold`, `split` and `replace`, whose searches share the steps. `groups x` gives the
groups of the last match, and nothing is searched again for them. On the forms that both
engines take they find the same matches and groups.

A step is one of the expression, or some that take one byte together, or a byte that a
reference compares. A search keeps what it has to come back to and what it remembers, which
grows with its steps at most and as a rule is far less. These
rules say what else could differ from one library to the next:

- A look finds its body once. The search does not come back into it for another match.
- The groups in `(?=x)` and `(?<=x)` keep what they have found. Those in `(?!x)` and
  `(?<!x)` never take part, as in Node.
- `(?<=x)` tries the nearest start first. That decides what its groups find, and Perl and
  Node can find something else there.
- A way that comes to the same step again without a byte ends. That is how `(a*)*` stops.

## Two expressions together

`env.std.regex.together` makes an expression that no text can say:

| Function | Answer |
| --- | --- |
| `both_in r x y` | An expression for the texts that `x` and `y` both match |
| `other_than_in r x` | An expression for the texts that `x` does not match |

```text
$ cat names.lyr
let env.core.(
  effect.(diverge, fail, log, state),
  failure.(oom),
  mem.(alloc, arena, mut),
  text.(str, string),
)
let env.std.(io.(println), regex, regex.(hit), regex.together)

let r := arena 1000000

let main :=
  | () -> (
    let word    := mut (regex.parse_in r raw "\b[a-z]\w*\b");
    let keyword := mut (regex.parse_in r "let|match|with");
    let other   := mut (keyword |> together.other_than_in r);
    let name    := mut (other |> together.both_in r word);
    let line    := "let total := match lettuce with";
    let names   := regex.fold (listed line) "" line name;
    println "names:${names}"
  )

let listed : str -> string -> hit -> string :=
  | line names x -> "${names} ${regex.part x line}"
$ lyr run names.lyr
names: total lettuce
value ()
```

What they give is a `regex` like any other, and each search takes the same time. It has no
groups. Of the matches that start first the longest one wins, whatever way the two
expressions would take.

- **They speak of the text of a match.** Without the `\b` above, `other_than_in` of a
  keyword still finds `le` in `let`, which is another text than `let`.
- **Edges see what stands around.** `^`, `$` and `\b` hold or fail in the new expression at
  the places where they do in the old ones.
- **Some pairs are too large.** Both functions go through all states that the two machines
  can be in together, before there is any text. If these are more than 1,000, or have more
  than 65,536 cells with one for each class of bytes, they fail with `too_large`. An
  expression such as `(a|b)*a(a|b){12}` has too many, since it remembers twelve letters.
  The same goes for states that take more than 520,000 words, as those of
  `(?:[ab]?){990}` do. The two expressions forget what they have learned.

## How it searches

One machine goes forward over the text. What it can still do at a place is a state. It
makes a state when a text first leads there and keeps the way to it in a table. After that a
byte costs two loads, whatever the expression is: `(a|a)*b` takes no longer than `a*b`. When
the table has 520,000 words it starts anew, so an expression that has more states than that
takes longer and no larger table. In a long text a sieve skips the bytes at which no match
can start.

`fold`, `split` and `replace` take a time that grows as the text does, too. A loop of `after`
can read the same bytes again and again: `.*a|b` looks for an `a` behind each `b`.
[design.md](design.md) has all of this.

## How it is tested

The suites of the package have what Go finds for one example after another, and the programs
in [tests/next/regex](../../../tests/next/regex/transcript.txt) draw theirs or go through
what is hard to say in a row:

| Test | What it asks |
| --- | --- |
| [spec](spec.lyr) | Each function of the module |
| [forms_spec](forms_spec.lyr), [ways_spec](ways_spec.lyr) | 226 expressions with all matches of a text and all groups: what a form stands for, and which way wins |
| [uses_spec](uses_spec.lyr) | 42 rows of the same kind, with expressions from programs in Go and JavaScript |
| [wrong_spec](wrong_spec.lyr) | What is wrong with a text that is no expression, and where |
| [draws](../../../tests/next/regex/draws.lyr), [draws_back](../../../tests/next/regex/draws_back.lyr) | 1,200 drawn expressions with three texts each. Both engines find what Go finds, with groups, parts and replacements |
| [looks](../../../tests/next/regex/looks.lyr) | Looks and references, with the answers of Perl |
| [both](../../../tests/next/regex/both.lyr), [draws_both](../../../tests/next/regex/draws_both.lyr) | Two expressions together, for examples and for all pieces of drawn texts |
| [laws](../../../tests/next/regex/laws.lyr) | What [chapter 46](../../.x/spec/46-library-laws.md#searches-with-an-expression) says |
| [strays](../../../tests/next/regex/strays.lyr) | Offsets, hits and names that fit nothing |
| [tables](../../../tests/next/regex/tables.lyr), [storage](../../../tests/next/regex/storage.lyr) | Texts that fill a table, and a provider that refuses |
| [tight](../../../tests/next/regex/tight.lyr), [tight_back](../../../tests/next/regex/tight_back.lyr), [tight_both](../../../tests/next/regex/tight_both.lyr) | Long texts and many searches with little storage |
| [few_steps](../../../tests/next/regex/few_steps.lyr) | How many steps a search takes, and that it stops when these are used up |
| [engines](../../../tests/next/regex/engines.lyr) | Both engines in one unit |
| [long](../../../tests/next/regex/long.lyr) | A text that is long enough for each sieve, with the answers of Go |
| [steady](../../../tests/next/regex/steady.lyr), [steady_back](../../../tests/next/regex/steady_back.lyr) | Expressions on which a search for each match, or one without a memory, would not end |

[replay](../../../tests/next/regex/replay.lyr) and
[replay_back](../../../tests/next/regex/replay_back.lyr) answer the cases on their input, for
a fuzzer that compares them with another engine.

## What it costs

The [benchmark](../../../.x/bench/regex/README.md) has 55 everyday uses and seven that are
made to be slow. On the first ones the library is 6.3 times as fast as the one before it,
where `regex` of Rust has 4.8, Node 3.3 and Go 0.4. Rust is ahead on short lines and on
searches for fixed words.

It pays for that with storage. These are slots of an arena, which gets none back:

| What | Slots |
| --- | --- |
| A small expression | From some 3,300 |
| The same after 32 KB of text | Up to some 30,000 more, for the entries for two classes |
| `fold`, `split` and `replace` | Up to some 30,000 more. If these are refused they go match by match, and fail only if what is left of the arena is too little for that |
| A start or groups that need a trace | They grow with the root of its bytes and with the open ways. `\w{64}\b` takes about 180,000 on 1 MB |
| An expression such as `.*a\|b` in `fold` | Three for each match of a line, to stay linear, and the arena counts up to four times that. A refusal is `oom` |
| An expression with very many states | Its table grows to 520,000 words, or until it has used up the arena |
| `backtrack` | Two for each place that it may come back to, and the arena counts up to four times that |

So give an expression with many states an arena of its own.

A program with `occurs` has about 23,000 of the 65,520 nodes of a
[unit](../core.md#what-the-language-lacks), and one with `fold`, `split` or `replace` 26,000
to 28,000. [Both engines](../../../tests/next/regex/engines.lyr) fit into one, but take some
490 KB of the 524,288 bytes that the [generator](../../generate/limits.md) can write. With
`together` or `hash_map` beside them a program can be too large.
