# Every change made to the received `.mind` source

`src/pr25_reference_AS_RECEIVED.mind` is the original as received, byte-for-byte
(sha256 `542532c9a03d5dc3006f33bea2fb1006bc4637eae270683d77b548186f93b265`,
verified against the `SHA256SUMS.txt` of the original as received). It does **not** compile.

`src/pr25_reference.mind` is the compiling version
(sha256 `18bf2915a81e73b3166593254fefcb3d34e03bdc574ea7e1cd5fbfd04e8fba47`).

## What was wrong

`mindc check` returned `fmt::drift` at line 21, then 33 — the parser rejects
the file before type-checking. Two causes:

1. **Compressed one-line blocks** — `while i < n { x = x * 2; i = i + 1; }`
2. **`else if` chains** — this `mindc` wants `else { if ... }`

Also: `-> bool` is sugar. The formatter rewrites `return true` → `return 1`
and `return false` → `return 0`. `bool` is i64 underneath.

## Proof the change is semantics-preserving

Token diff, comments stripped and `true`/`false` normalised to `1`/`0`:

```
orig tokens:      2707
formatted tokens: 2723
ADDED:   ['{', '}']   counts = {'{': 8, '}': 8}
REMOVED: none
```

**8 added brace pairs, nothing removed.** That is exactly the `else if` →
`else { if }` desugaring and nothing else. No identifier, operator, literal or
control-flow token changed.

Reproduce:

```sh
python3 docs/token_diff.py
```

## Why this matters more than it looks

A formatter that silently alters semantics would invalidate every downstream
gate, and "the formatter looked right" is not a property you can rely on. The
change was therefore verified mechanically rather than trusted. The token diff
is the receipt.

## v0.5.0: three unused parts of the v0.4 gate route

The v0.4 gate route (`verify/run_gates.sh`, built through the MLIR backend) holds three
parts that no check reads. No file is removed. For each part, this section says what it
is and which check of the native gate runner `gate/` (`pr25gate`) covers it now.

1. **The second build `REF2` of gate 4** (`verify/run_gates.sh`, lines 52 and 53). Gate 4
   builds the reference a second time as the project `pr25ref2` and takes its SHA-256
   (`h2`). Nothing reads `h2`: the gate compares `h1` with `h3`, a clean rebuild under the
   first name (lines 66 to 68). The comment on lines 54 to 58 gives the reason: the
   package name differs between the two projects, so the two binaries are not equal.
   Not wired, because a compare with `h2` would compare two programs with different
   names. Covered by G4 of `pr25gate`: for each project, `mindc clean`, build, keep the
   ELF, `mindc clean`, build, and compare the two ELF files byte by byte under one
   package name.
2. **Gate 6** (`verify/check_compiled_output.sh`). Gate 6 gives the rebuilt binary to
   `check_compiled_output.sh`, which compares its output with
   `verify/EXPECTED_OUTPUT_NOT_EXECUTED.txt`. That file is byte-equal to
   `EXPECTED_OUTPUT.txt` (both SHA-256
   `96f7ce8e59d4a40afa5b5a89f8c917f3708c9a4fc1641b63ee93041bf31bf922`), the file that gate 2
   compares already. So gate 6 repeats gate 2 on the same five lines. Covered by G2 of
   `pr25gate`: mode `selfcheck` of the native model must exit 0 and print exactly
   `EXPECTED_OUTPUT.txt`, and the first differing line is printed. The script stays as a
   way to check a binary that was built elsewhere.
3. **`parity_digest()`** (`src/pr25_parity_digest.mind`, line 446). No function calls it:
   `main` calls `parity_records()` only, and gate 5 compares the 221,184 records one by
   one. It is the MIND form of the rolling checksum `h = (31 * h + result + 7) mod
   1000000007` that the Python script of gate 5 prints with `--digest`; the comments of
   both files say that a rolling checksum admits constructed collisions. Not wired.
   Covered by the SHA-256 of the 221,184 records of the model mode `table 0`: `pr25gate`
   prints it in its receipt line (see `GATE_LOG.md`), and the line says whether it equals
   the digest of row h of `expected/w0_digests.txt` (the record of the last v0.4 gate run;
   row c, the record of the Python reference, holds the same digest).

## v0.5.0: the port to the native backend

The v0.4 source does not build on the native backend: the backend refuses a
`bool` value outside a direct condition. The native project `model/` therefore
holds an i64 token copy of `src/pr25_reference.mind`. The copy keeps every line
number. Its changes are the hunks of `../model/TOKEN_COPY_RECEIPT.txt` (the
output of `diff ../src/pr25_reference.mind ../expected/port_snapshot.mind`):

- a `bool` value is written as `i64`;
- `! x` is written as `(x == 0)`;
- `fn` is written as `pub fn`;
- `main` is renamed `run_reference_checks`;
- the two header lines say so.

The rules of these changes are declared in `../expected/port_declared_changes.txt`.
Gate G13 of `gate/` (link 2 of the source chain) compares the token streams of the
v0.4 source and of the port snapshot against that list: a difference that no rule
declares is a failure, and each rule must be used exactly its declared number of
times. Link 1 checks the formatting change described above, and link 3 checks that
the model project gives the same 16 tables and the same five self-check lines as the
port snapshot. `docs/token_diff.py` is legacy and is not run by any gate of v0.5.

The second change (the faulty-fold witnesses). Before, the two witnesses of the
mutation check of the model counted constants (`found = found + 1` and
`let vacuous_mutant: i64 = 1;`), so they could not fail. In v0.5 the two faulty
folds (a STALE verdict read as PASS, and acceptance of the empty set of required
obligations) are executed on a witness input, and each witness counts only when the
faulty fold accepts the input and the real fold rejects it. The two functions are
`stale_witness_detected` and `vacuous_witness_detected` of `../model/src/model.mind`.
The output of the model does not change. The full list of the changes from the port
snapshot to `model/` is `../expected/model_additions.txt`.
