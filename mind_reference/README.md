# PR-25 reference model in MIND

This directory holds the finite PR-25 admission/permit model written in
[MIND](https://github.com/star-ga/mind), and the checks that run on it. Every
program here is built on the native backend of the public mindc 0.10.4 release
and run by the gate runner in `gate/`.

The project sources are MIND. They are compiled by the public mindc 0.10.4 release, a Rust-hosted compiler. This is not a self-hosted toolchain.

## Claim boundary

These are logical reference-model results. They are not simulation, not
hardware validation, not certification and not a physical robot safety proof.
The 25 families are candidate requirement families. The number 25 is not
claimed to be complete or minimal. The model has ten trusted Boolean summaries,
four permit states and a freshness bit. The 25 verdict positions are logical
slots, not the physical semantics of PR-01 to PR-25. No sensor truth, plant
dynamics, actuator lag, stopping distance, scheduling, cryptography or
persistent replay state is modeled. Expiry is an abstract invalidation event,
not elapsed physical time.

## Results

Every count below is a count of `../results/results.txt`, written by the gate
runner from one full run. G15 compares each marked count with that file.

- The model has <!--r:g07.states-->3,078 reachable states and
  <!--r:g07.transitions-->83,106 transitions. The longest shortest path from
  the initial state has <!--r:g07.witness-->12 steps.
- The table of the model (table 0) has <!--r:g05.table00.records-->221,184
  records (8,192 state encodings x 27 events). `spec/` gives the same records.
  The SHA-256 of the table equals the digest of the v0.4 Python baseline.
- The tables of the variants 1 to <!--r:g06.variant_files-->23 are equal in the
  model and in `spec/` (<!--r:g06.tables-->23 tables).
- The 42 variants of v0.4 are executed and <!--r:g08.detected_total-->42 are
  detected: <!--r:g08.graph_found-->15 graph variants and
  <!--r:g08.fold_variants_detected-->27 fold variants. Eight added variants (16
  to 23) are reported apart and never summed with the 42:
  <!--r:g08.g8b_observer-->7 are found by the history observer,
  <!--r:g08.g8b_part_a-->0 by the 10 v0.4 properties.
- The model with the helper shared by its oracle (coupled mode) passes the
  omitted-required-set variant with <!--r:g09.coupled_states-->3,088 states and
  <!--r:g09.coupled_transitions-->83,376 transitions, and the judge rejects it.
- The fold has <!--r:g10.fold_states-->6 states and
  <!--r:g10.fold_transitions-->72 transitions. <!--r:g10.words-->271,453 words
  and <!--r:g10.positional-->302 positional cases equal `spec/`.
- The malformed-input boundary: <!--r:g11.part1.records-->7,000 descriptor
  records equal the separately written oracle.
- The lint finds <!--r:g12.shared-->0 function bodies shared between the five
  program groups after token normalisation. The model equals the port in all
  <!--r:g13.link3.tables-->16 tables.
- The page data re-reads <!--r:g16.states.checked-->3,078 states from the
  exporter.

The records of the model's data tables are published as MAP records of a mic@3
artifact (`model/artifact/`). The trace hash covers the IR body only. The MAP records of an unsigned artifact are pinned by the SHA-256 of the file. The artifact is not signed.

## Reproduce

The gates run against the MIND compiler `v0.10.4` release. In the root of a
fresh clone of this repository, download the Linux x86-64 archive, verify its
published SHA-256, and extract it into the folder `mindc-0.10.4/` there (use the
matching asset on another platform):

```sh
curl -fLO https://github.com/star-ga/mind/releases/download/v0.10.4/mindc-linux-x64.tar.gz
curl -fLO https://github.com/star-ga/mind/releases/download/v0.10.4/mindc-linux-x64.tar.gz.sha256
sha256sum -c mindc-linux-x64.tar.gz.sha256
mkdir -p mindc-0.10.4
tar -xzf mindc-linux-x64.tar.gz -C mindc-0.10.4
./mindc-0.10.4/mindc --version
```

Then, still in the repository root, build the gate runner and run every gate
(two commands):

```sh
MINDC="$PWD/mindc-0.10.4/mindc"
cd mind_reference/gate && "$MINDC" build && target/debug/pr25gate "$MINDC"
```

The run exits 0 only when every gate passes. The gate table, what each gate
proves and what it does not, is in `../README.md`; the modes and fixtures of the
runner are in `gate/README.md`. `pr25gate "$MINDC" selftest` exits 0 only when each gate
went red on its own committed fixture or mutant.

## Folders and files

```
model/               the model, native exporter and modes (README.md); pack/ writes the page data
spec/                a second code shape of the transition table, derived from the model
judge/               the second view: part A (10 v0.4 properties), part B (history observer)
boundary/            the malformed-input classifier
boundary_oracle/     the oracle of that boundary, written apart from the classifier
v04port/             the v0.4 source as a native program (the i64 token copy)
gate/                the gate runner pr25gate, its fixtures and its pinned lists
evidence/            per-source-file mic@3 evidence (gate G14)
expected/            pinned records: compiler, digests, the port snapshot
docs/CHANGES_TO_SOURCE.md   every edit to the received source, with proof
INTERFACE.md         the codes and forms that the programs share
```

## v0.4 records

These files are records of v0.4.0. They stay in the tree, are not run by any
gate of v0.5, and are not changed:

```
src/pr25_reference.mind              the v0.4 model, built through the MLIR route
src/pr25_reference_AS_RECEIVED.mind  the original, byte-for-byte (does not compile)
src/pr25_parity_digest.mind          emits all 221,184 transition records
EXPECTED_OUTPUT.txt                  expected counts of the v0.4 gate
GATE_LOG.md                          verbatim gate output of the v0.4 run, 2026-09-13
verify/EXPECTED_OUTPUT_NOT_EXECUTED.txt  copy of the expected counts
```

The scripts of `verify/`, `docs/token_diff.py` and `model/mkpins.sh` are legacy:
each starts with a comment that names the gate that replaces it.

The cross-language comparison is a v0.4 result. The Python reference and the
MIND source (same authors) agreed on all 221,184 records
(`221184/221184 transition records identical`, tag `v0.4.0`, `GATE_LOG.md`).
The v0.4 comparison was a record-by-record diff, not a checksum: a rolling
checksum admits constructed collisions, so equal digests do not establish equal
transcripts. In v0.5 the baseline digest is pinned in G5 and the gates are MIND
only. Both implementations have the same authors; this is not third-party
certification.

## What this evidence licenses

**Can be said:** the finite reference model exists as MIND source, builds on the
native backend of mindc 0.10.4, is deterministic run to run, is byte-identical
across clean rebuilds, and agrees record for record with `spec/` on the tables
above. `spec/` is a second code shape of a table derived from the model; it
shares its derivation and state encoding. `judge/` part B reads only the event,
the output and the nine condition bits. No part is third-party work.

**Cannot be said:** that the 25 requirement families are verified; that a robot
is protected; or that this is third-party certification.

## Known open items

1. **Per-variant cross-language parity.** The v0.4 comparison covers the
   baseline only. In v0.5 the variants 1 to 23 are compared between the model
   and `spec/`, which share their derivation.
2. **Compiler pin.** The pin is the `star-ga/mind` `v0.10.4` release archive and
   its published SHA-256 (`expected/compiler.txt`). `GATE_LOG.md` records the
   compiler of the v0.4 run (`mind 0.10.2`) and stays a historical record.
