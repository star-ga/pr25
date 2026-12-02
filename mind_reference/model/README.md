# PR-25 native exporter

A MIND program that searches every reachable state of the PR-25 finite reference
model and prints each record as text. It builds with the public `mindc 0.10.4`
release on the **native backend** (`mindc build --backend native`). The compiler
reports `via the pure-MIND native-ELF backend (zero MLIR/LLVM/clang)`; the build
also finishes with an empty `PATH` (command in "Build and run"), so it starts no tool
that it must find on `PATH`. The files outside this folder that need the MLIR route
are listed in `../README.md`; their MIND sources are unchanged.

```
Mind.toml
src/model.mind     the model rule: a token-level copy of ../src/pr25_reference.mind, with additions
src/props.mind     two property checkers (separated oracle; checker that shares the model helper)
src/variants.mind  the 15 graph variants: search, first counterexample, changed records
src/out.mind       table helpers and a buffered number writer
src/pins.mind      pinned digests of the transition tables of the 16 rule sets
mkpins.sh          writes src/pins.mind from the H and G lines of one run of the exporter
src/main.mind      enumeration, flag column, printing, digest self-check; modes export K and pins; dispatch
src/modes.mind     the argument modes (section Modes)
src/folds.mind     the fold modes words, positional, e2e, foldvar V, foldpos V and their check foldcheck
src/page.mind      the mode events K and the text of src/pins.mind for the mode pins
TOKEN_COPY_RECEIPT.txt   every line of the token copy that differs from the public source
```

## The model copy

`src/model.mind` writes bool values as `i64` because the native backend of
0.10.4 refuses a bool value outside a direct condition. `!x` is written as
`(x == 0)`, `fn` as `pub fn`, and `main` as `run_reference_checks`; two header
lines say so. The token copy is kept byte for byte as `../expected/port_snapshot.mind`.
`TOKEN_COPY_RECEIPT.txt` lists every changed line. It is the output of
`diff ../src/pr25_reference.mind ../expected/port_snapshot.mind`, run in this folder. The
copy is not proven equal to the public source by anything except that diff and the
gate below. `src/model.mind` is the token copy with additions: the self-check runs the
two faulty witness folds, variants 16 to 23, and the variant limit 23. Each addition is
listed, with file and line, in `../expected/model_additions.txt`.

## Build and run

In the root of a fresh clone, fetch and check the compiler release first; it goes
to `mindc-0.10.4/` in the repository root (commands in `../README.md`, section
Reproduce). Then, from the repository root:

```sh
MINDC="$PWD/mindc-0.10.4/mindc"
cd mind_reference/model
"$MINDC" check
"$MINDC" build --backend native
./target/debug/pr25export > export.txt
sha256sum export.txt
```

To show that the build needs no tool on `PATH`, build with an empty `PATH` and
compare the binary (the compiler is given by its full path):

```sh
env -i PATH=/nonexistent "$MINDC" build --backend native; echo $?
sha256sum target/debug/pr25export
```

Expected: exit status 0 and the same binary SHA-256 as below. This shows that the
build does not look up a tool on `PATH`; it does not show how the compiler is
written inside.

`Mind.toml` names the native backend (`[build] backend = "native"`), so `mindc build`
without the flag builds the same binary.

Expected: `mindc --version` prints `mind 0.10.4` on its first line; `check` and `build` exit 0 (`check`
also prints a note that 3 `.mind` files below this folder are not in its source
set: they are the files of `pack/`, a separate package); the
binary is 157,614 bytes with SHA-256
`410bb0a1556a92ac05822ec2cd08c80e6330c280457b96a3bb0c370d57a1f95e` (two clean builds
give the same bytes); the program exits 0; `export.txt` is 594,043 bytes, 6,279
lines, with SHA-256

```
4b228f500b68f57d2f5f773527f9933fdf7225ee4f0b995604f55bdaf4d954b6
```

The binary hash is a record of one build, not a pin: the gate pins the output.

## What it prints

One tagged line per item, numbers separated by one space.

| Lines | Meaning |
|---|---|
| first 5 | the five counts of `../EXPECTED_OUTPUT.txt`: `3078`, `83106`, `271453`, `302`, `42` |
| `S` x 3,078 | state: index, 13-bit encoding, depth, parent index, parent event, ten flags, permit, binding, flag column |
| `T` x 3,078 | transitions of that state for events 0..26, each as `4 * next index + output` (83,106 records) |
| `H` | two digests of the whole index-form transition table |
| `M`, `O`, `P`, `R` x 15 | per variant 1..15: full graph size and first counterexample of the separated oracle (`M`); the same for the checker that shares the model helper (`O`); first property hit per transition (`P`); number of records that differ from the baseline (`R`) |
| `Q` x 11 | per property code 1..11: number of the 15 graph variants whose first hit is that property, and the sum of the `P` counts of that property |
| `C` | counts of the exported data: `C 3078 83106 27 15 27 42` (states, transitions, events, graph variants, fold variants, variants) |
| `D` x 27 | the 27 fold variants, each with its detected flag |
| `X` | `X 27 15 6 42 33`: detected by the fold, by the separated oracle on graphs, by the shared-helper checker on graphs, and the two totals |
| `G` x 16 | digest of the full 8,192 x 27 transition table of each rule set (baseline and 15 variants) |
| `K` | `K 0`: number of digests that differ from `src/pins.mind`; the program exits 6 when it is not 0 |

Expected summary lines: `X 27 15 6 42 33` and `K 0`. For variants 7 to 15 the
shared-helper checker prints `O m 3088 83376 0 0 0` (no hit in 3,088 states and 83,376
transitions); the separated oracle finds a counterexample for each of them.

## Modes

With no argument the program prints the export described above. With an argument it
runs one mode. Arguments are decimal (`0`, or a digit 1-9 and at most 8 more digits);
any other argument list gives no output and exit status 2. The mode code is in
`src/modes.mind`; the model rule stays in `src/model.mind`.

| Mode | Output and exit status |
|---|---|
| `selfcheck` | exactly the 5 lines of `../EXPECTED_OUTPUT.txt`; exit 0, nonzero when a check fails |
| `table K` (K 0..23) | 221,184 lines; line 27*s+e+1 holds the decimal of `model_step(s, e, K)`, s 0..8191, e 0..26; each line ends with one line feed; nothing else; exit 0 |
| `coupled M` (M 1..23) | the search of variant M with the checker that shares the model helper; one line `PASS <states> <transitions>` or `FAIL <states> <transitions> <property code> <trace length>`; exit 0 for both |
| `rdiff K` (K 1..23) | one line `R <K> <a> <b>`: a = records (s, e) with s reachable in the baseline graph where `model_step(s, e, K)` differs from `model_step(s, e, 0)`; b = the same count over the states reachable in the graph of variant K; exit 0 |
| `range` | lines `F <acc> <letter> <fold_step(acc, letter)>` for acc -2..9 (outer loop) and letter -2..13 (192 lines); `W <length> <fold_word(0, length)>` for length -1 and 6; `M <s> <e> <k> <model_step(s, e, k)>` for (s, e, k) = (-1,0,0), (8192,0,0), (0,-1,0), (0,27,0), (0,0,-1), (0,0,24); last line `T <calls out of range> <calls refused>`; exit 0 only when the two counts are equal (and no call inside the ranges is refused) |
| `words` | 271,453 lines `W <length> <word> <r1> <r2>`, words in order of length 0 to 5, then word value 0 to 12^length - 1 (letter j is (word / 12^j) % 12); r1 = `fold_word(word, length)`; r2 is `-`: `model.mind` holds no second fold; exit 0 |
| `positional` | 300 lines `P <position> <letter> <r>` (position 0..24 outer, letter 0..11; r = `positional_fold(position, letter, -1)`), then `Q 1 <r>` (25 entries N/A PASS) and `Q 2 <r>` (the empty word): the two closing cases of `check_positional_cases`; 302 lines; exit 0 |
| `e2e` | 271,453 lines `A <length> <word> <out>` in the order of `words`: out = the output code of start after issue (events 0 then 1, variant 0) from the state with obligations = "all required pass", applicability = "resolved" and required set = "some required" of the fold state of the word, the other seven flags 1, permit NONE, binding stale; exit 0 |
| `foldvar V` (V 1..27) | 271,453 lines `W <length> <word> <r>` in the order of `words` for fold variant V: 1..25 the fold without letter V - 1, 26 a STALE verdict read as PASS, 27 acceptance without the "some required" bit (the numbering of the `D` lines); exit 0 |
| `foldpos V` (V 1..27) | the 300 `P <position> <letter> <r>` lines of `positional` (same form, same order, no `Q` lines) with r computed by fold variant V on the case: slot `position` holds the letter and the other 24 slots hold PASS; V outside 1..27 prints nothing and exits 2. The variants 6..25 differ from the fold on no word of length 0 to 5, and only on these cases |
| `foldcheck` | checks the row tables that `words`, `positional`, `foldvar V` and `e2e` print, and counts the text of each mode through the same print call with the writing turned off: line `w <rows> <r1 = 1> <admitted by specification_word> <text lines> <text bytes>`, line `p <rows> <P lines as expected> <Q lines as expected> <text lines> <text bytes>`, 27 lines `V <V> <words that differ from r1> <positional cases that differ> <text lines> <text bytes>`, line `a <rows> <NORMAL outputs> <mismatches> <text lines> <text bytes>`, last line `F <failed checks>`; the text must have 271,453 lines (302 for `positional`) and the bytes that the line form gives by arithmetic; exit 0 only when every check holds |
| `export K` (K 0..23) | the export above with the `S`, `T`, `H` and `C` lines computed on the graph of variant K; `export 0` is byte-equal to the run with no argument. For K > 0 the graph is not compared with the closed form and the `H` digests are not compared with `src/pins.mind` (they pin the baseline) |
| `events K` (K 0..23) | 10 lines `Y <k> <n> <z>`, k = 0..9 (flag k), by the behaviour of variant K from the initial state: z = 1 when the binding is stale after the events issue, invalidate k; n = 1 when the events invalidate k, issue, start give no NORMAL output (flag k is a normal condition); exit 0 |
| `pins` | the text of `src/pins.mind`, computed from the digests of the `H` and `G` lines; exit 0 |

Expected: `table 0` has the SHA-256
`075d0205e91f03ea7ffa439c2f5d96f37f4469bd3bc058aa6b5e43a52502e417`, and tables 0 to 15
have the digests `f.0` to `f.15` of `../expected/w0_digests.txt`; `coupled 9` prints
`PASS 3088 83376`; `range` ends with `T 104 104`; `rdiff 16` to `rdiff 23` print
`R 16 36 18`, `R 17 2044 2044`, `R 18 4 4`, `R 19 1030 1030`, `R 20 36 18432`,
`R 21 2 2`, `R 22 2 2`, `R 23 58 58`; `foldcheck` prints `w 271453 2541 2541 271453 3923668` and
`p 302 300 2 302 2642`, ends with `a 271453 2541 0 271453 3380762` and `F 0`; its `V` lines
end with `271453 3380762` and begin `V 1 3421 7`, `V 2 3420 7`, `V 3 3409 7`, `V 4 3330 7`,
`V 5 2839 7`, `V 6 0 7` to `V 25 0 7`, `V 26 5425 25`, `V 27 1365 0` (the slot variants 6 to 25 leave out
a slot that no word of length 0 to 5 has; each of them differs on 7 positional cases);
`export 7` prints `C 3088 83376 27 15 27 42`; `events 0` prints `Y k 1 1` for k = 0..8 and
`Y 9 0 0`; `pins | cmp - src/pins.mind` exits 0.

Variants 16 to 23 are rule changes added to `model_step`, one branch each: 16 a restore
makes a READY binding fresh; 17 issue does not test the nine conditions; 18 issue is
accepted while a permit is READY or ACTIVE; 19 protect gives its output and does not
withdraw the permit; 20 an invalidation does not make the binding stale unless the permit
is ACTIVE; 21 discard drops an ACTIVE permit with no output; 22 loss of logging makes a
READY binding stale; 23 a restore gives a CONSUMED permit back as READY and fresh. They
are not part of the 42 variants of the export, and the export does not change with them.

Each check of a mode can fail. The trees under `../gate/fixtures/model/` are this project
with one changed hunk in `src/model.mind`; their `selfcheck` (or `range`) exits nonzero.
`../gate/fixtures/model/e2e_swap` changes `src/folds.mind`: the fold-to-flag mapping of `e2e`
with flags 2 (required set) and 9 (logging) exchanged; its `e2e` output differs on 1,365
lines and its `foldcheck` exits 1. (An exchange of two of the flags 0 to 2 gives the same
`e2e` output: start tests the nine conditions together.)
`../gate/fixtures/model/write_inverted` changes `src/folds.mind`: the write branch of the print call (`if write == 1`) is inverted (`if write != 1`), so `words` prints no line while `foldcheck`, which counts the text with the writing turned off, still exits 0; only a comparison of the printed text sees it.
`../expected/model_additions.txt` names each tree and its change.

## Check it

From the repository root:

```sh
MINDC="$PWD/mindc-0.10.4/mindc" ./mind_reference/verify/run_native_export_gate.sh
```

The script builds twice and compares the binaries, runs the program twice, compares
the output with the pinned SHA-256, the first five lines with `EXPECTED_OUTPUT.txt`
and the summary lines, and then runs the **Python leg**: it compares every state, all
83,106 transitions, the per-variant lines (the `M`, `O`, `R` and `P` lines of the 15
graph variants, with the property codes) and the total lines (`Q`, `C`, `X`) with the
public Python model in `../../reference_model/`. It prints the count of compared
values (423). The script fails closed when a tool or an input is
missing. The Python leg is a cross-language comparison with the v0.4 Python model;
a later version replaces it with a MIND comparison.

## Regenerate the pins

`src/pins.mind` holds the digests that the program checks itself against. To write it
again from one run of the exporter:

```sh
./mkpins.sh export.txt > src/pins.mind
```

The script reads the `H` and `G` lines of `export.txt`. The mode `pins` prints the same
text from the digests that the program computes (`./target/debug/pr25export pins | cmp - src/pins.mind`).
The gate fails when the output differs from its pinned SHA-256.

## What this does not show

- It is a logical reference model. It is not a simulation, hardware validation,
  certification, or a physical robot safety proof.
- The number 25 is not claimed complete or minimal. The 42 faulty variants are a
  selected set; detecting them is not a coverage figure.
- The project sources are MIND. They are compiled by the public mindc 0.10.4 release, a Rust-hosted compiler. This is not a self-hosted toolchain.
- Equality with the Python model is shown for the items the gate compares. It is
  same operator, same machine, not third-party review.
- `X` counts, `O` lines and `P` lines depend on the variant definitions in
  `src/variants.mind` and `src/props.mind`; property numbers are labels of the
  public Python checkers.
