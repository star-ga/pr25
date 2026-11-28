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
src/main.mind      modes, the gate table, totals, unit tests
src/selftest.mind  mode selftest over the pinned fixture list
API.txt            gate form, context, spawn, and the pinned list of io.mind functions
PROJECTS.txt       the projects of the repository
FIXTURES.txt       the pinned fixture list of the selftest
fixtures/runner/   committed trees laid out like the repository root
```

Logs and copies go to `target/` of this folder (`g<gate>_<project index>_<what>`).

## Fixtures

| Tree | Expected result |
|---|---|
| `fixtures/runner/good` | `TOTALS: pass=4 fail=0`, exit 0 |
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
line. `path` is a folder (or a data file) below `mind_reference/gate/fixtures/`,
relative to the repository root; a `.` may stand between two bytes of a word.

| gate | mode | The line holds when |
|---|---|---|
| `all` | `-` | `tree <path>` exits 0 and prints `PASS G<n>` for each gate of the gate table |
| `G0` | `-` | `tree <path>` with a wrong mindc file (`/proc/self/exe`) exits 1, G0 prints `  FAIL  sha256 `, and each gate prints `FAIL G<n>` |
| `exec` | `-` | `exec-table <path>` exits 1 and prints `  refused: PROJECTS.txt line ` |
| `table` | `-` | the gate project of the tree builds, and run on its own root it exits 1 and prints `  FAIL  no result` |
| `G<n>` | `-` | `tree <path>`: with `fail`, exit 1 and `FAIL G<n>`; with `pass`, `PASS G<n>`; for n > 1 also `PASS G1` (the tree was built). G<n> must be in the gate table |
| `G<n>`, expect `wait` | `-` | G<n> (1 to 16) is not in the gate table and `pin` is `-`: the path (a folder or a file) is there. No gate runs, and the line counts for no gate. A `wait` line for a gate of the table is refused |
| `G<n>` | a word | the folder is a project: `mindc build --backend native` exits 0, and its ELF with that one argument exits 1 to 125 (`fail`) or 0 (`pass`). The selftest adds this ELF path to its exec table |

`pin` is `-` or a compiler SHA-256 (G<n> lines only): when line 2 of
`../expected/compiler.txt` holds another digest, the line expects the other result.
The program runs itself (`target/debug/pr25gate`) for each tree line, so each line
also runs G0. Logs go to `target/sel_<line>.txt`.

Exit status 0 only when every line held, G0, `all` and each gate of the gate table
have a held line of their own with mode `-` (the gate itself ran and went red), and the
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
- G3 and G4 compare runs and builds on one machine; they say nothing about another
  machine or another compiler.
