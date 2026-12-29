# Regular expressions

[Benchmarks](../README.md) · [The library](../../../lyren/std/regex/README.md) ·
[Its design](../../../lyren/std/regex/design.md)

[cases.tsv](cases.tsv) has 62 expressions as programs in Go and JavaScript use them. The
last column says where one comes from. The cases were fixed before the engine was written.

The numbers say how many times as fast as the library at `5ffd3664` an engine is, as the
geometric mean of a group. Brackets say how many cases count if not all do: Rust and Go
have no looks, and Node does not end one hostile case in 30 seconds.

| Group | Work | Cases | Now | Rust | Node | Go |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `search` | Few matches in a long text | 16 | 10.8 | 9.9 | 2.1 | 0.2 |
| `tokens` | Matches nearly everywhere | 6 | 3.3 | 1.1 | 1.8 | 0.1 |
| `checks` | Whether a short line fits | 9 | 1.8 | 3.3 | 1.5 | 0.3 |
| `groups` | The parts of a line | 9 | 22.5 | 15.8 | 17.5 | 4.7 |
| `edits` | `replace` and `split` | 9 | 3.2 | 2.6 | 2.0 | 0.1 |
| `looks` | Looks and references | 3 | 19.2 | – | 50.0 | – |
| `first_use` | Reading an expression for one use | 3 | 2.7 | 1.1 | 3.7 | 4.6 |
| **Everyday** | All above | 55 | **6.3** | 4.8 (52) | 3.3 | 0.4 (52) |
| `hostile` | Expressions and texts that are made to be slow | 7 | 260 | 10.9 (5) | 26.8 (6) | 0.2 (5) |
| **All** | | 62 | **9.5** | 5.2 (57) | 4.1 (61) | 0.4 (57) |

The hostile cases are hundreds or thousands of times as fast, and the last row owes its
size to them. **Everyday** leaves them out. On the 52 of those that Rust
takes, the library has 5.9.

The engine was tuned on these cases. On 2,000 drawn expressions over 150 KB of the same
texts, `fold` was 3.1 times as fast as before. About one in ten was slower, one in a hundred
took more than three times as long, and the worst one 7.6 times. The
[design](../../../lyren/std/regex/design.md#what-is-not-there) names worse ones.

[results.tsv](results.tsv) has the nanoseconds of each case, the median of three runs on
Linux x86-64 (AMD EPYC) on 2026-12-29. The others are `regex` 1.13.2 of Rust, Node 24.21 and
`regexp` of Go 1.26, with programs that do the same work and are not kept here.

## Run it

[run.lyr](run.lyr) takes the work, the expression and the form of a case, and the text as
its input. It prints a hash of what it has found and the nanoseconds of its shortest round.
[run_back.lyr](run_back.lyr) does so with the engine that goes back. The expression has
learned the text by then, but for the work `parse`.

[texts.tsv](texts.tsv) says what a text is: files of this repository, or so many pieces
that [draw.lyr](draw.lyr) makes of [grammar.tsv](grammar.tsv). The files change, so give two
revisions the same texts. From the root, after `./x boot`:

```bash
lyr=$(cat .work/boot-path) here=.x/bench/regex out=$(mktemp -d)
for program in run run_back draw; do
  "$lyr" build $here/timing.lyr $here/$program.lyr --out "$out/$program" >&2
done
tail -n +2 $here/texts.tsv | while read -r name kind source; do
  case $kind in
    files) (set -f; git ls-files -z -- $source | xargs -0 cat) ;;
    lines) "$out/draw" "$name" "$source" $'\n' < $here/grammar.tsv ;;
    row)   "$out/draw" "$name" "$source" < $here/grammar.tsv ;;
  esac > "$out/$name.txt"
done
tail -n +2 $here/cases.tsv | tr '\t' '\037' |
  while IFS=$'\037' read -r group name text work expression form _; do
    case $work in back_*) program=run_back ;; *) program=run ;; esac
    echo "$group/$name $("$out/$program" "$work" "$expression" "$form" < "$out/$text.txt" | sed -n 1p)"
  done
```

Two engines agree on a case if their hashes do.
