# pr25gate: the native gate runner

A MIND program that builds the MIND projects of this repository and checks them. It
builds with the public `mindc 0.10.4` release on the **native backend**
(`mindc build --backend native`). It starts only two kinds of program: the mindc file
named on its command line, and the ELF files that `mindc build` writes below
`mind_reference/<project>/target/`. Each program runs with an empty environment.

The gates check the finite reference model programs of this repository: logical
reference-model results only. They are not simulation, not hardware validation, not
certification, and not a physical robot safety proof.

## Build and run

`MINDC` is the absolute path of the mindc 0.10.4 release (see `../README.md`). From the
repository root:

```sh
cd mind_reference/gate
"$MINDC" check
"$MINDC" build --backend native
target/debug/pr25gate "$MINDC"
target/debug/pr25gate "$MINDC" tree mind_reference/gate/fixtures/runner/wrong_output
```

The last command is the negative control: it must exit nonzero. The program must be
started as `target/debug/pr25gate` in this folder; it checks that this path is the
running file, and it exits 2 otherwise.

## Modes

| Command | What it does |
|---|---|
| `pr25gate <mindc>` | G0, then every gate of the gate table on the repository |
| `pr25gate <mindc> tree <dir>` | the same, with `<dir>` as the root (a folder laid out like the repository root, relative to the repository root or absolute) |
| `pr25gate <mindc> exec-table [<dir>]` | prints the exec table: the mindc path, then one ELF path per project |
| `pr25gate <mindc> unit` | fixed-vector tests of `io.mind` and `run.mind` |
| `pr25gate <mindc> selftest` | G0, then each line of `FIXTURES.txt`; see "Selftest" |
| `pr25gate <mindc> unit-res` | fixed-vector tests of the result key store (`src/res.mind`): keys stored, malformed keys and values refused, a key stored twice refused, the text of the store in byte order, the UTC form |
| `pr25gate <mindc> results-write` | G0, then every gate of the gate table but G15; only when all of them pass, it writes `results/results.txt` and `results/RESULTS_ARTIFACT_SHA256SUMS.txt` (see "Results"). The folder `results/` must exist |
| `pr25gate <mindc> gate-run` | the same run as `pr25gate <mindc>`, then it writes `results/GATE_RUN.txt` (see "Results") |
| `pr25gate <mindc> evidence-write [<dir>]` | G0, the list `EVIDENCE_FILES.txt`, every emit and verify of G14; only when all pass, it writes the evidence files `../evidence/<project>/<stem>.mic3` and `../evidence/TRACE_HASHES.txt` again (exit 0 written, 1 a check failed and nothing was written, 2 the context cannot be opened). Every project must be built first (G1 builds them) |
| `pr25gate <mindc> export` | the page data exporter check (`src/art.mind`): the model output has the SHA-256 of `EXPORT_PIN.txt`, `selfcheck` exits 0, `pins` equals `../model/src/pins.mind`; red controls `fixtures/pagedata/export_pin_changed.txt` and `pins_changed.txt` (replaces `verify/run_native_export_gate.sh` and `model/mkpins.sh`) |
| `pr25gate <mindc> artifact` | the artifact check (`src/art.mind`): two builds of `pr25.mic3` equal, `ARTIFACT_SHA256SUMS.txt`, `mindc verify` and `inspect`, the body and MAP split, the MAP block equals `records.txt` line by line, one changed record changes the file SHA-256 and not the trace hash; red control `fixtures/pagedata/records_one_changed.txt` (replaces `verify/run_artifact_gate.sh`) |
| `pr25gate <mindc> g16` | G16 alone (the same function as in the gate table) |
| `pr25gate <mindc> site <out dir> [<results dir>]` | the check of a built page (`src/site.mind`): the pins of the page files equal `<results dir>/site_pins.txt`, hashed names, each `data-k` number of `research/pr25.html` equals `numbers.txt`, no banned word of the G15 list, each brand SVG holds 25 ring marks and 1 square. `<out dir>` and `<results dir>` may be absolute, relative to the working folder, or relative to the repository root (tried in this order); `<results dir>` is `results` when not given; exit 0 pass, 1 fail, 2 a folder cannot be opened |
| `pr25gate <mindc> site-write <out dir> [<results dir>]` | writes `<results dir>/site_pins.txt` (sha256sum lines of `brand/pr25/*`, `data/pr25/*` and `research/pr25/*.pdf`, names in byte order) and `numbers.txt` (the `data-k` keys of `NUMBERS_MAP.txt` with the value of their result key in `<results dir>/results.txt`) |
| `pr25gate <mindc> sums-write <root>` | `src/sums.mind`: reads the names of `<root>/SHA256SUMS.txt`, hashes each listed file, and writes the lines `<64 hex>  ./<path>` in byte order of the path (one line per file, the file itself not listed) into that file. A name that is empty, starts with `/`, holds a `..` component or is listed twice is refused, and so is a listed file that cannot be read (nothing is written). `<root>` is relative to the working folder or absolute |
| `pr25gate <mindc> sums <root>` | exit 0 only when `<root>/SHA256SUMS.txt` equals the text that `sums-write` would write: right hashes, byte order, one line per file. The first differing line is printed with the committed and the expected text |
| `pr25gate <mindc> links <root>` | `src/links.mind`: for each `.md` file listed in `<root>/SHA256SUMS.txt`, every inline link `](x)` that is not `http://`, `https://`, `mailto:` or `#...` must name a listed file (the anchor after `#` is cut; the path is read from the folder of the Markdown file; `..` that leaves `<root>`, a leading `/` and a directory are dead). Not read: fenced blocks, text between backticks of one line, and Markdown files below `mind_reference/gate/fixtures/`. A dead link prints `<path>:<line>: dead link <target>`; a run that reads no Markdown file fails |
| `pr25gate <mindc> claims <root> <word file>` | `src/claims.mind`: every text file listed in `<root>/SHA256SUMS.txt` (not `.pdf`, `.bin`, `.mic3`; the run prints how many it skipped) is scanned for each line of the word file (one word or phrase per line, A to Z and a to z equal, any other byte exact). A hit prints `<path>:<line>: <word>`. Exit 0 only with no hit. The word file stays outside the tree |

Each gate prints a title, its own `  PASS  ...` and `  FAIL  ...` lines, and one line
`PASS G<n>` or `FAIL G<n>`. The last line is `TOTALS: pass=N fail=M`. Exit status: 0
only when every gate of the table passed; 1 when a check failed; 2 for a bad argument,
a bad start folder or a folder that cannot be opened.

## Gates

| Gate | Check |
|---|---|
| G0 | precondition, not counted: the SHA-256 of the mindc file equals the digest on line 2 of `../expected/compiler.txt` of the repository. When G0 fails, no gate runs and every gate is FAIL. |
| G1 | for each project of `PROJECTS.txt`: `mindc check` exits 0, `mindc build --backend native` exits 0, the ELF exists |
| G2 | the ELF of the project `model` exists, and in mode `selfcheck` it exits 0 and prints exactly `mind_reference/EXPECTED_OUTPUT.txt` of the root; the first differing line of both files is printed |
| G3 | 10 runs of that mode give one result (one output hash, one exit status) |
| G4 | for each project: `mindc clean`, build, keep the ELF, `mindc clean`, build, compare the kept ELF with the new one byte by byte |
| G5 | model `table 0` and spec `table 0` give the same 221,184 records and their SHA-256 is W0(c); part B of `../INTERFACE.md` equals the files of `../spec/rules`; negative controls on `fixtures/spec/one_row` (`src/g05.mind`) |
| G6 | model `table K` and spec `table K` give the same records for the variants 1 to 23, and the count of compared tables equals the count of variant files; negative control on `fixtures/spec/one_row` (`src/g05.mind`) |
| G7 | the judge on model table 0: BFS census, closed form, grant safety and progress; `pr25judge test` runs the red and green fixtures of `fixtures/judge/` and must print `test: pass=42 fail=0` (`src/g07.mind`) |
| G8 | judge mode variants on model tables 0 to 23: the 15 graph variants found by part A with a trace, each equal to ../expected/v04_record.txt in property and trace length; G8b: variants 16 to 23 with both parts, apart from the 42; rule-row mutants; red controls fixtures/judge/v04_record_wrong.txt, fixtures/judge/observer_minus_h1.tbl (src/g08.mind) |
| G9 | model coupled 9 prints PASS 3088 83376 and the judge rejects model table 9 with a property and a trace; red controls fixtures/judge/coupled_fail.txt, fixtures/judge/g09_nothing.patch (src/g09.mind) |
| G10 | `src/g10.mind`: model `range` into judge `foldbfs` (6 states, 72 transitions); model `words` against spec `wordlist` over the 271,453 words; model `positional` against spec `poslist` (302 lines); the 27 fold variants: model `foldvar V` and `foldpos V` against `wordlist` and the P lines of `poslist`, printed text compared; model `e2e` gives NORMAL exactly when `wordlist` admits; red controls on `fixtures/judge/fold_hand3.txt`, `fold_hand3_out.txt`, `e2e_changed.patch` and `wordlist_flipped.patch` |
| G11 | the malformed-input boundary: descriptor records of `pr25boundary` and `pr25boracle` (row d of `../expected/w0_digests.txt`), the list cases of both programs, the model range refusal (`src/g11.mind`) |
| G12 | no shared function body, file or symlink across model, spec, judge, boundary and boundary_oracle; the io copies; first the lint core pairs of `fixtures/lint/PAIRS.txt` (`src/g12.mind`, `src/lint.mind`, `src/tok.mind`) |
| G13 | the source chain AS_RECEIVED, v0.4 reference, port snapshot, v04port = model; first the red pairs of `fixtures/tokendiff/PAIRS.txt` (`src/g13.mind`, `src/tokendiff.mind`, `src/tok.mind`) |
| G16 | the page data (`src/g16.mind`): the five tables of the packer equal `../model/pack/PACK_SHA256SUMS.txt` and the W0(g) rows of `../expected/w0_digests.txt`; the variant, property, count and manifest records of `../model/artifact/records.txt` equal the exporter lines M, O, R, P, Q, C, X; the ten event summaries of `events 0` equal the events records; the 3,078 states (index, encoding, depth, parent, flag, 10 bits, permit, binding) and the 83,106 transitions equal the tables; `export 7` gives another page data set; red controls `fixtures/pagedata/records_logging_normal.txt`, `states_one_entry.u16le.bin`, `depth_one_byte.u8.bin` |
| G15 | first the controls of `fixtures/results/PAIRS.txt`; then the results and the public text: the store of this run equals `results/results.txt`; each marker `<!--r:<key>-->` in `README.md`, `mind_reference/README.md` and `docs/PR25_Verification_Note_v0.5.md` stands right before a number (digits, with commas between digits) equal to the value of the key; no word of the banned list in a `.md` file; the compiler and oracle sentences in `README.md` and the Note; the MAP sentence in each `.md` file that names MAP; the results artifact (`src/g15.mind`, `src/res.mind`, `src/res_run.mind`) |
| G14 | per-source-file evidence: for each file of `EVIDENCE_FILES.txt` a second emit gives the same bytes as the committed `.mic3` file, `mindc verify` gives the result of its class, and the trace hashes equal `../evidence/TRACE_HASHES.txt` (`src/g14.mind`) |

The gate table (`main_gate_ids` in `src/main.mind`) runs G1 G2 G3 G4 G5 G6 G7 G8 G9 G10 G11 G12
G13 G14 G16 G15 in this order. G15 runs last: it compares the keys that the gates before it
stored in this run.

After the gates, a run on the repository (not on a tree) prints one receipt line: the five
lines of model mode `selfcheck`, the record count and the SHA-256 of model mode `table 0`,
and whether they equal `../EXPECTED_OUTPUT.txt` and the digest of row h of
`../expected/w0_digests.txt` (the records of the last v0.4 gate run). The receipt is a
record, not a gate: it does not change the totals or the exit status.

`PROJECTS.txt` lists one project folder below `mind_reference/` per line. A line that is
not a plain relative folder (for example `/bin/mkdir`) is refused, and then no gate runs.

The project that holds the running `pr25gate` (here: `gate`) is built into copies:
`mindc build` writes its output file in place, and writing a running program fails with
"Text file busy". So G1 builds it to `target/g1/pr25gate`, and G4 builds it twice, to
`target/g4a/` and `target/g4b/`, with no `mindc clean` (a clean would remove the folder
of the running program and the output folder).

## Files

```
Mind.toml          package pr25gate, backend native
src/io.mind        byte strings, files, compare, decimal and hex writers, SHA-256 (canonical copy)
src/run.mind       exec table, project list, context, spawn
src/g00_04.mind    gates G0 to G4
src/g05.mind       gates G5 and G6
src/g07.mind       gate G7
src/g11.mind       gate G11
src/g12.mind       gate G12 (with src/lint.mind and src/tok.mind)
src/g13.mind       gate G13 (with src/tokendiff.mind and src/tok.mind)
src/g14.mind       gate G14 and mode evidence-write
src/g15.mind       gate G15: results, markers, banned list, required sentences, controls
src/res.mind       result key store, mode unit-res, results/results.txt
src/res_run.mind   results artifact and results/GATE_RUN.txt
src/main.mind      modes, the gate table, totals, unit tests
src/sums.mind      modes sums-write and sums, and the list of listed names
src/links.mind     mode links
src/claims.mind    mode claims
src/selftest.mind  mode selftest over the pinned fixture list
src/sel_form.mind  the line form of FIXTURES.txt and the text search of the selftest
src/sel_model.mind  the selftest step that runs G10 with a wrong model fixture
API.txt            gate form, context, spawn, and the pinned list of io.mind functions
PROJECTS.txt       the projects of the repository
FIXTURES.txt       the pinned fixture list of the selftest
EVIDENCE_FILES.txt the source files of G14 and their class
fixtures/<area>/   committed fixtures: runner, model, lint, tokendiff, spec, judge,
                   boundary, evidence, results (FIXTURES.txt names each entry with a
                   comment for each group)
```

Logs and copies go to `target/` of this folder (`g<gate>_<project index>_<what>`).

## Fixtures

| Tree | Expected result |
|---|---|
| `fixtures/runner/good` | G1 to G4 PASS (the tree holds only the model, so the gates of the other projects FAIL), exit 1 |
| `fixtures/runner/judge_red` | a small model (mode `table` prints one line) and a small judge whose mode `check` prints the pinned line of G7 and whose mode `test` ends with `test: pass=41 fail=1`: G1 PASS, G7 FAIL (only on the count of the red and green fixtures), exit 1 |
| `fixtures/runner/build_refused` | G1 FAIL (the native backend refuses the model, build exit 3); G2, G3 FAIL (no model ELF); G4 FAIL; exit 1 |
| `fixtures/runner/wrong_output` | G2 FAIL (first difference at line 3), exit 1 |
| `fixtures/runner/nondeterministic` | G2 FAIL (an extra line 6), G3 FAIL (10 results), exit 1 |
| `fixtures/runner/tampered_pair` | G4 FAIL (`G4_PAIRS.txt` names two ELF files that differ at byte 200), exit 1 |
| `fixtures/runner/exec_mkdir` | `PROJECTS.txt` line 2 `/bin/mkdir` refused, every gate FAIL, exit 1; `exec-table` of this tree exits 1 |
| `fixtures/runner/refused` | a program that the native backend of mindc 0.10.4 refuses (a `bool` result used under `!`, build exit 3): G1 FAIL. Its line in `FIXTURES.txt` is pinned to the compiler SHA-256; under a compiler that builds it, the line expects G1 PASS |
| `fixtures/runner/gate_removed` | a tree with its own gate project: the runner with gate 4 removed from its run list (`main_gate_run`); run on its own root it prints `  FAIL  no result` for gate 4 and `TOTALS: pass=3 fail=1`, exit 1 |

With `/bin/true` as the mindc path, G0 fails and every gate is FAIL.

## Selftest

`pr25gate <mindc> selftest` runs G0, then each line of `FIXTURES.txt` (the pinned list:
a fixture folder that is missing makes its line fail). A line is
`<path> <gate> <expect> <mode> <pin>`, one space between fields; `#` starts a comment
line. `path` is `.` (the repository root) or a folder (or a data file) below
`mind_reference/gate/fixtures/`, relative to the repository root; a `.` may stand
between two bytes of a word. `expect` is `pass`, `fail`, `wait`, `control` or `data`.

| gate | mode | The line holds when |
|---|---|---|
| `all`, path `.` | `-` | the full gate table on the repository root (`pr25gate <mindc>`) prints `PASS G<n>` for each gate of the gate table, except `FAIL G<n>` for a gate that a line `. G<n> fail - -` expects to fail; the exit is 1 when such a line exists, else 0. It runs once (log `target/sel_root.txt`); the `control` lines read its output. Valid lines with path `.`: `. all pass - -` and `. G<n> fail - -` |
| `G<n>`, path `.`, expect `fail` | `-` | G<n> is in the gate table: the full run on the root exits 1 and prints `FAIL G<n>`. |
| `all` | `-` | `tree <path>` exits 0 and prints `PASS G<n>` for each gate of the gate table |
| `G0` | `-` | `tree <path>` with a wrong mindc file (`/proc/self/exe`) exits 1, G0 prints `  FAIL  sha256 `, and each gate prints `FAIL G<n>` |
| `exec` | `-` | `exec-table <path>` exits 1 and prints `  refused: PROJECTS.txt line ` |
| `table` | `-` | the gate project of the tree builds, and run on its own root it exits 1 and prints `  FAIL  no result` |
| `G<n>` | `-` | `tree <path>`: with `fail`, exit 1 and `FAIL G<n>`; with `pass`, `PASS G<n>`; for n > 1 also `PASS G1` (the tree was built). G<n> must be in the gate table |
| `G<n>`, expect `control` | `-` | a red control that G<n> runs in every run of itself: G<n> is in the gate table, `pin` is `-`, the path is there, the run on the repository root prints `PASS G<n>`, and a line of its G<n> section that starts with `  PASS  ` names the path (without `mind_reference/`), or names the `PAIRS.txt` of the area of the path, a line of which names the path. Counts as the red coverage of G<n> |
| `G<n>`, expect `data` | `-` | G<n> is in the gate table and `pin` is `-`: the path is there (a file that the gate reads and that is not a red control, or the description of an area). No gate runs, and the line counts for no gate |
| `G<n>`, expect `wait` | `-` | G<n> (1 to 16) is not in the gate table and `pin` is `-`: the path (a folder or a file) is there. No gate runs, and the line counts for no gate. A `wait` line for a gate of the table is refused |
| `G10`, expect `fail` | `asmodel` | the folder is a project (a wrong model): it builds (`mindc build --backend native`, exit 0), the run on the repository root passes G10 with the real model (the positive control), and G10 run with this folder as the model of PROJECTS.txt fails (its `FAIL` lines are in the selftest log). Counts as the red coverage of G10 |
| `G<n>` | a word | the folder is a project: `mindc build --backend native` exits 0, and its ELF with that one argument exits 1 to 125 (`fail`) or 0 (`pass`). The selftest adds this ELF path to its exec table |

`pin` is `-` or a compiler SHA-256 (G<n> lines only): when line 2 of
`../expected/compiler.txt` holds another digest, the line expects the other result.
The program runs itself (`target/debug/pr25gate`) for each tree line, so each line
also runs G0. Logs go to `target/sel_<line>.txt`.

Exit status 0 only when every line held, G0, `all` and each gate of the gate table
have a held line of their own: for `all` the line `. all pass - -` (or a tree that passes
every gate), for G0 and each gate a red tree with mode `-` (the gate itself ran and went
red) or a `control` line (the gate ran the control in its run on the repository root), and the
fixture set is pinned: each entry of `mind_reference/gate/fixtures/` is a folder (an
area), and each entry of an area (a folder or a file) is the path of a line. So a fixture
folder that is removed makes its line fail, and a fixture folder with no line makes the
selftest fail. The project lines (a mode word) check the model's own modes; they do not
count for a gate.

## Limits

- The program sets no time limit on the programs it starts: wrap a run in `timeout`.
- `mindc clean` leaves an empty file `.mind-build.lock` in each project folder it
  cleans.
- `fixtures/runner/gate_removed` holds a copy of `../expected/compiler.txt` (its gate
  program reads the copy for G0). When the pinned compiler changes, that copy changes too,
  and the `refused` line expects the other result.
- G7 prints no path of `fixtures/judge/` (its PASS line counts the red and green fixtures),
  so the judge fixtures have `data` lines, and the tree `fixtures/runner/judge_red` holds
  the red coverage of G7.
- The core pair `fixtures/lint/renamed` holds the layout case of the lint (names and
  layout changed); the tree `fixtures/lint/renamed_copy` is formatted, because G1 runs
  `mindc check` on it and the check refuses a file with another layout.
- G3 and G4 compare runs and builds on one machine; they say nothing about another
  machine or another compiler.

## Results

Each gate stores every number that it prints under a result key `g<NN>.<name>` (NN the
gate number in two digits, for example `g05.table00.sha256`). A key is 1 to 96 bytes of
`a-z`, `0-9`, `_`, `.` and `-`; a value is a decimal integer, 64 lower-case hex digits, or
one word (printable ASCII, no space). A key is stored once per run. G7 stores no key yet.

`results/results.txt` holds the keys of one run of the gates G1 to G14 and the lines of
`../evidence/TRACE_HASHES.txt`: one `key value` line per key, keys in byte order, a final
line feed. Mode `results-write` writes it; G15 compares the keys of each run with it byte
for byte and names the first key that differs (the keys of the run are in
`target/g15_results.txt`). A change of a source file changes some keys (for example the
ELF SHA-256 of G4 and the trace hashes), so the file is written again after it.

The results artifact `target/pr25_results.mic3` is `../model/src/model.mind` compiled by
mindc with `--emit-evidence` and one `--evidence-attr ga.star.pr25.results.<key>=<value>`
per line of `results/results.txt`, in the records format version 1 of
`../model/artifact/README.md` (`i` and the decimal of an integer, `s` and the text of a
hex digest or a word). G15 builds it twice, compares the two files byte by byte, runs
`mindc verify --require-deterministic` on it, and compares its SHA-256 line with
`results/RESULTS_ARTIFACT_SHA256SUMS.txt`. The artifact is not committed. The trace hash
covers the IR body only. The MAP records of an unsigned artifact are pinned by the
SHA-256 of the file. The artifact is not signed. One call of mindc 0.10.4 accepted
20,000 attributes (measured).

`results/GATE_RUN.txt` is the record of one full run (mode `gate-run`): `utc` (the time of
the run), `mindc_sha256`, `sha256sums_sha256` (the SHA-256 of `SHA256SUMS.txt` when the run
ended, before the file was written), one `PASS G<n>` or `FAIL G<n>` line per gate, the
TOTALS line, and one line `receipt <old file> <check> <value>` per row of the table of the
older scripts and records that the native projects replace. The value is the result key
that the check measured in this run (for example the SHA-256 of model table 0 for
`mind_reference/verify/independent_reference.py`), `pass`, `fail`, `equal` or `differs`
(a byte compare), the digest of the W0(h) receipt line, or `unverified` when no gate of
this run measures it. `../GATE_LOG.md` stays the dated record of v0.4.

### Fixtures of G15

`fixtures/results/PAIRS.txt` lists the control folders of G15, one line
`<folder> <kind> <detail>`. Each folder is laid out like a root (`README.md`,
`mind_reference/README.md`, `docs/PR25_Verification_Note_v0.5.md`,
`results/results.txt`). G15 runs its text checks on each folder in every run: `good` gives
no finding; `wrong_number` a marker whose number is not the value of its key;
`marker_no_key` a marker whose key is not in the results file; `banned_word` and
`independent_spec` a word of the banned list; `no_bound_sentence` a README without the
compiler sentence; `map_no_bound` a file that names MAP without the MAP sentence. For
`changed_number` G15 compares its `results/results.txt` with the one of `good` and must name
the key with the changed number. In these folders each `@bound@` stands for the compiler
sentence, so no committed fixture holds a word of that sentence that the banned list
names.
