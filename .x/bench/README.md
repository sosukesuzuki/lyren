# Benchmarks

For incremental builds, see the [synthetic DAG](scale.md) and the
[real workspace probe](workspace.md). The latter runs the packed CLI
against generated packages and checks cache reuse and failure behavior.
The [library probe](std/README.md) times programs that use `lyren/std`.
The [JSON Lines probe](json_lines.md) reads a stream of usage records and sums
two counters with the scanner, JSON reader and JSON Pointer lookup.
[Regular expressions](regex/README.md) has 62 uses of them, beside Rust, Node and Go.
[Are We Fast Yet](awfy/README.md) compares compilers by the same 12 programs in each language.
What each [newer pass](optimizer.md) of the optimizer brings has two pages, of which
[passes.md](passes.md) has the latest, and so have
[fewer calls](calls.md), the [time that the passes take](optimize.md), the [time of a check](checker.md) and the
[time of lyr itself](driver.md).
Another one has a loop that takes [four items a round](window.md).
[Commands for WebAssembly](commands.md) are held against those of MoonBit and Wado, in bytes and
in milliseconds.
What changed for [containers in place](containers.md) and for programs with
[other workers](workers.md) stands on pages of their own.

## Timing the library and Are We Fast Yet

Both reports use [the same clock conversion](core/timing.lyr) in full Lyren.
The [imports](report_imports.lyr) come first after `--` in each build so
the joined host and report can call the lowered modules. The host still
captures the program's two output streams separately.

Both reports prepare the command and destination prefixes once. The
[command planner](core/programs.lyr) puts the Lyren source before
`--out` and the Go or Rust source after the destination. The host
creates a port destination only after finding its source. Run
`"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_ports.lyr`
to check the record order, reuse across names and missing sources.

Both reports require a successful Lyren build before using its output
path, even if an executable already exists there. For the library's
optional Go, Rust and MoonBit builds, status 127 skips that compiler.
Other nonzero statuses fail the report. The [program checks](core/check_programs.lyr)
cover both cases.

After boot, run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check.lyr`
from the root. The [check](core/check.lyr) exits silently with status zero.
It covers decimal prefixes, the second colon in an upstream timing line,
a tick across a second boundary and the one-hour limit.

Both reports [check the whole run count](core/buffers.lyr) before
building a program. RUNS must be a positive decimal u32. Leading zeros
are fine. Signs, whitespace, extra bytes and overflow fail. A valid count
too large for the table still fails when the first row needs its storage.

The [sample table](core/samples.lyr) reserves each row's first word for
the executable and keeps measured times in ascending order after it.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_samples.lyr`
to check the warmup, ascending and descending values, ties and a short row.
The [test](core/check_samples.lyr) reads the words with the binary library
and checks the bytes beside the row as well. The library report checks
that all four columns fit before placing Lyren, Go, Rust and MoonBit
handles. An unavailable tool still occupies a column with a zero handle.
The writer inserts each time after earlier ties. A run of identical
measurements takes one word write per sample and keeps every copy.
The launcher and both writers require whole rows. A column is checked
before multiplication, and a measured round must fit its own row even
when the table has room for more words.

Both reports rotate the starting column once per round. An unavailable
tool keeps its place in that rotation. The next slot is one past the
turn just launched. Before writing a result, the selector checks that
the turn belongs to the supplied row and the program is present.
For example, with A, a missing program and C, round one skips the
missing program, runs C and wraps to A. A cursor just past C cannot
write to A even though both rows fit. The row stride includes one
handle and one word per measured round, so the selector can recover
the number of rounds from it. Both reports reject a table size that
would wrap a 32-bit word before allocating the table.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_launches.lyr`
to check sparse columns, the warmup, the last launch and size limits.

For a populated column the [cell writer](core/cells.lyr) needs a 24-byte
buffer. It truncates both times to tenths of a millisecond and uses the
upper middle sample for an even run count. A missing program gives ` |`.
The reader requires a stride of whole words. Only the requested row
has to fit, so a partial following row does not hide a complete one.
The reports pass readings by value to a single output buffer. The
library needs 96 bytes for four cells and AWFY needs 168 for seven.
Each cell starts at the previous end. An invalid cell makes the whole
write return zero before any timing cells are published.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_cells.lyr`
to check the exact text, sample selection and short buffers.

Both reports keep the [same buffers](core/buffers.lyr) across programs.
For one through four measured rounds the table is too short to hold
the widest row, so the first program reserves a separate output buffer.
From five rounds on, the writer can overwrite the completed table.
Each report copies the text before the next program clears the handles.
Check both sides of that boundary and reuse with a short table.

```bash
bash .x/join.sh --raw -- .x/bench/core/check_buffers.lyr > .work/check-buffers.lyr
"$(cat .work/boot-path)" exec --dialect full --interpret .work/check-buffers.lyr
```

The AWFY report reads [one row per program](awfy/programs.tsv) in run order.
The [reader](core/programs.lyr) takes the source stem, three tab-separated
harness arguments and the expected first line. Keep the answer independent
of the iteration count. For example, CD runs 250 iterations and expects
`CD 10830`. The report requires twelve rows and a final LF.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_programs.lyr`
to check field boundaries and rejection of malformed rows. The same reader
checks the end after 12 AWFY or 22 library programs. A missing row is
invalid. Any bytes before the host's trailing NUL after the last row
mean an extra program.

Both reports [compare the first line](core/answers.lyr) after stopping
the timer. The comparison ends at LF, NUL or the end of the buffer.
Later lines can contain timing output. A CR before LF still counts.
Warmup and measured launches share a capture buffer across all rows.
The [reader](core/answers.lyr) asks for at least 32 bytes on first use
so a longer short answer can fit too. It includes one byte for the
terminating NUL and restores it when the next program prints less.
When a capture no longer fits, both reports double the previous capacity
up to 4096 bytes. A first capture over 31 bytes or a jump beyond that
growth gets its exact length plus one. This bounds spare room for short
lines while the host retains all previous buffers. Allocation happens
after the clock stops.
AWFY keeps the path to `request.json` across rows. Every timed launch
opens it again and transfers the descriptor to the process launcher.
A harness time needs a byte after the second colon
in the current capture, even when an earlier capture had more digits.
AWFY version commands use the same first-line boundary. The
[shared harness selector](core/programs.lyr) visits the same columns for
versions and timing, keeping Node in column 6 even without the ports.
The version list ends with the original checkout and its optional ports.
For each configured tool the [report](awfy/report.lyr) saves two
[record handles](core/samples.lyr) during the version pass. One runs
the availability check and the other starts the benchmark command.
Every row repeats the check before appending its own harness arguments.
A tool can disappear or return without moving the other columns.
Run `"$lyr" exec --dialect full .x/bench/core/check_paths.lyr` to check
the first and last pairs, missing handles and clipped storage.
A specialization verifier row must end at its first delimiter, before the host buffer's
extra NUL.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_answers.lyr`
to check line endings, unequal lengths and raw bytes.

The [time selectors](core/runs.lyr) use elapsed wall time for all
library programs and for Lyren in AWFY. The library report rejects
a different answer before checking the hour limit. AWFY uses the
harness time for external columns. The [six harnesses](awfy/README.md)
put one ASCII space after the second colon. The reader requires that
space followed by one or more decimal digits fitting a u32. A bare
number and a number followed by `us` both work. Zero is a valid time.
Missing or overflowing digits fail the run.
To use the report's module names, join the [test](core/check_runs.lyr)
as the entry after `--` and keep its dependencies in full Lyren.

```bash
bash .x/join.sh --raw -- .x/bench/core/check_runs.lyr > .work/check-runs.lyr
"$(cat .work/boot-path)" exec --dialect full --interpret .work/check-runs.lyr
```

## Native process probe

The [native report](native.lyr) uses the [comparison driver](../compare.lyr)
in the same child process as the specialization benchmarks. That process first
[builds and checks a standalone Linux lyr](../standalone.lyr).
That compiler builds [mix.lyr](mix.lyr) and its independent
[reference](reference.lyr). The only external-language sources in this
probe are three short [comparison inputs](../../tests/bench/).
An unavailable tool is listed as skipped. A present tool that fails
to compile or produces the wrong bytes fails the probe.

Run from the workspace root on Linux x86-64 with GNU time, Hyperfine
1.18 or later, jq and the existing CI transport. Use a fresh absolute
temporary directory without spaces for the Hyperfine command.

```
# Build "$work/probes" with the commands of .x/checks.md.
mkdir -p reports
"$work/probes" native "$work"
```

The fixture reads a one-byte seed. For n from one million down to one,
update h to the low 32 bits of 1664525 times h plus n plus floor(h / 65536).
Write the final value as four little-endian bytes. The oracle computes the
low and high halves separately with carry. Each of its eight answers must
match the fixed little-endian bytes before measuring the native programs.

One warmup (42) precedes seven seeds (0, 1, 17, 98, 128, 203, 255).
The [selector](core/samples.lyr) uses the same schedule for seed files
and launches. Check the order and end with
`"$lyr" exec --dialect full .x/bench/core/check_launches.lyr`.
The starting slot rotates each round. The selector skips unavailable
tools and stops at each seed boundary. During warmup the driver saves
the command handles for each available executable in a separate 36-byte
row. Measured rounds select the row by its timing slot and check the
executable handle before reuse. The [sample writer](core/samples.lyr)
checks the round, rotation and handle again before storing a time
and peak together. It returns the next launch or seed request.
Only the path of `reports/seed` stays
fixed. The driver replaces the file contents and checks
the next seed against all three reference programs before another launch.
Run `"$lyr" exec --dialect full .x/bench/core/check_probes.lyr` to check
skipped columns, clipped command rows and stale handles.
Each timed run uses Hyperfine
without a shell, with a file for stdin and a fresh empty output file.
The [filename writer](core/csv.lyr) appends `-<index>.json` to
`reports/<executable name>` using the record store's transfer window.
The [specialization report](specialization/report.lyr) reuses the command
arguments for its five repetitions and gives each export its own index.
Run `"$lyr" exec --dialect full .x/bench/core/check_csv.lyr` to check
the suffix, including a ten-digit index and a clipped window.

The driver checks the four bytes after every run. A separate checked
launch under GNU time records peak RSS for each seed. The native and
specialization probes store the time and peak together after both
launches return the expected bytes. An invalid timing slot cannot raise
the peak. NA means that the OS reported zero for every sample.
Compilation is outside the timer.

The native and specialization probes [read decimal measurements](core/timing.lyr)
from GNU time, jq and du. A byte below 33 ends the number. Any other
non-digit fails the probe. The [report driver's limit](../report.lyr)
allows another digit only when the value so far is at most 429496728.
The reader uses the [record store](../../lyren/build/native/records.lyr)'s
32 KiB transfer window. It carries the value across window boundaries
until a delimiter or the end of the record. Only then does a zero wall
time fail. A disk or RSS reading must start with a digit. An explicit
zero is valid, even if the delimiter starts the next window. An empty
record or leading whitespace fails before the report can use the value.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_measurements.lyr`
to check delimiters, split digits, clipped windows and the exact overflow boundary.

The [probe driver](../probes.lyr) joins the [native imports](native_imports.lyr)
before the host, outside all measurements. The [sample reader](core/samples.lyr)
reads a 36-byte slot for each tool. The handle and peak RSS precede seven
sorted times. The CSV row reports the fourth, first and seventh times,
in that order. A zero handle skips the slot.
The [path writer](core/samples.lyr) checks the entire four-slot layout
before storing the Lyren, Rust, Go and Zig handles in that order.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_paths.lyr`
to check the handle bytes, skipped tools and untouched measurements.
The CSV reader walks all four slots in tool order. A clipped slot fails
the report even when its handle is zero.
Run `"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_native.lyr`
to check sparse slots, zero RSS and a truncated final slot. The same
check exercises the specialization report's five timings. Its 28-byte
row leaves the first word unused and keeps peak RSS in the second word.
Insertion starts after those two words. The third timing is the median.
The native writer accepts measured rounds 1 to 7. The specialization
writer takes indices 0 to 4. Both check the row before insertion so an
extra measurement cannot overwrite the next executable handle.

After the executable name the [native CSV writer](core/csv.lyr) needs
at most 58 bytes for the five measured fields, sample count and LF.
Only a zero RSS becomes `NA`. Run
`"$(cat .work/boot-path)" exec --dialect full .x/bench/core/check_csv.lyr`
to check field order, zero values, full-width numbers and short buffers.
The same test covers selecting CSV lines and `SKIP ` notes from compare.log
in their original order, including a last line without LF. Linux rereads
the saved CSV before Markdown conversion and requires a line beginning
with `lyr,`. Native fields have no quoting or embedded commas. The driver
converts only the data rows of a copy, leaving the saved CSV and the bytes
after its last row untouched.

See reports/native.md for the table, native.csv for machine-readable
results and the per-language JSON files for the individual measurements.
compare.log lists baseline versions and skips. The earlier Rust harness
timed pipes and measured memory in the same launch. Avoid combining
samples collected by the two methods into one time series.

### Check both recurrences in full Lyren

The [probe](native.lyr) uses the packed `$work/lyr` to build the
[direct recurrence](mix_full.lyr) and [split-word oracle](reference_full.lyr)
once in `$work/native-probes`. The [compiler policy](core/programs.lyr)
requires both builds to succeed, even if a destination already exists.
Before each round the probe runs both executables outside the timer.
Each must give the same four fixed bytes for that seed.
The [standalone Linux driver](../../lyren/build/native.lyr)
still builds only S0. The [layout tests](../../tests/compiler/native/layout.lyr)
also need the S0 image of [mix.lyr](mix.lyr).

From the root after boot, compare every seed in Bash. Seed 42 must give
`3d 3c 0b 46` in hex, one of the [eight fixed answers](core/samples.lyr).
On empty input the oracle must exit with status 1 and write nothing to
standard output. The direct recurrence uses the S0 end-of-input word
`0xffffffff` as its seed in that case.

```bash
set -euo pipefail
lyr=${LYREN:-$(cat .work/boot-path)}
dir=$(mktemp -d .work/reference.XXXXXXXX)
"$lyr" build --dialect full .x/bench/reference_full.lyr --out "$dir/oracle"
"$lyr" build --dialect full .x/bench/mix_full.lyr --out "$dir/mix"
for seed in {0..255}; do
  printf -v octal '%03o' "$seed"
  printf '%b' "\\0$octal" > "$dir/seed"
  "$lyr" exec --dialect s0 .x/bench/reference.lyr < "$dir/seed" > "$dir/s0"
  "$dir/oracle" < "$dir/seed" > "$dir/full"
  "$dir/mix" < "$dir/seed" > "$dir/direct"
  test "$(wc -c < "$dir/full")" -eq 4
  cmp "$dir/s0" "$dir/full"
  cmp "$dir/full" "$dir/direct"
done
printf '*\x00\xff' | "$dir/oracle" > "$dir/warmup"
printf '\x3d\x3c\x0b\x46' | cmp - "$dir/warmup"
printf '*\x00\xff' | "$dir/mix" | cmp - "$dir/warmup"
"$lyr" exec --dialect s0 .x/bench/mix.lyr < /dev/null > "$dir/eof"
"$dir/mix" < /dev/null | cmp - "$dir/eof"
status=0
"$dir/oracle" < /dev/null > "$dir/empty" || status=$?
test "$status" = 1
test ! -s "$dir/empty"
```
