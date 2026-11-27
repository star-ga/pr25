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
API.txt            gate form, context, spawn, and the pinned list of io.mind functions
PROJECTS.txt       the projects of the repository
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

With `/bin/true` as the mindc path, G0 fails and every gate is FAIL.

## Limits

- The program sets no time limit on the programs it starts: wrap a run in `timeout`.
- `mindc clean` leaves an empty file `.mind-build.lock` in each project folder it
  cleans.
- G3 and G4 compare runs and builds on one machine; they say nothing about another
  machine or another compiler.
