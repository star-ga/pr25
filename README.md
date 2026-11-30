# PR-25 — The 25 Robot Commandments

**Candidate assurance requirement families for consequential robot actuation.**

Public technical paper, verification note, and reference model.
Version 0.5.0 · STARGA
(the v0.4 documents below keep their own version and date: 13 September 2026)

---

## The central requirement

**NO UNADMITTED CONSEQUENTIAL ACTION.**

Within a declared operating domain, fault model and trust boundary, commanded
consequential actuation must remain covered by a currently valid normal or
protective contract.

For normal authority, every applicable hard obligation due at that decision
point must PASS. FAIL, UNKNOWN or STALE does not confer normal authority. A
missing required obligation is not permission. "Not applicable" requires a
justified operating-profile decision.

Denying normal authority is not the same as removing power. A moving robot may
need to brake; a manipulator may need to retain a load. Protective behaviour
needs its own valid contract, operating envelope and response bound.

---

## Contents

| File | Pages | What it is |
|---|---|---|
| `PR25_Public_Technical_Paper_v0.4.pdf` | 18 | All 25 candidate requirement families, admission rules, evidence requirements, physical-assurance boundaries, worked example, validation plan, open proof obligations, 16 references |
| `PR25_Verification_Note_v0.4.pdf` | 3 | What was executed, the verification weakness found and repaired, exact counts, source hashes, reproduction commands, limits |
| `PR25_Public_Brief_v0.4.pdf` | 4 | Short introduction and the complete 25-family index |
| `docs/PR25_Verification_Note_v0.5.md`, `docs/PR25_Verification_Note_v0.5.pdf` | 8 | The v0.5.0 verification note: what each gate executes, the counts, the evidence files, the limits |
| `reference_model/` | — | Executable finite reference model (Python), the v0.4 record: runnable, standard library only, byte-frozen |
| `mind_reference/` | — | The finite model in MIND, with the checks, the second code shape (`spec/`), the second view (`judge/`) and the gate runner `gate/` that runs them; see `mind_reference/README.md` |
| `results/` | — | `results.txt`, the counts of one full gate run, written by the gate runner; `GATE_RUN.txt`, the receipts of that run |

---

## What the evidence covers

The finite reference model has <!--r:g07.states-->3,078 reachable states and
<!--r:g07.transitions-->83,106 transitions, exhaustively enumerated over 27
events each. The longest shortest path from the initial state is
<!--r:g07.witness-->12 steps. The model is written in MIND. Every table of its
transition relation has <!--r:g05.table00.records-->221,184 records (8,192 state
encodings x 27 events).

What each check holds is stated in the gate table below. The faulty variants:
the 42 variants of v0.4 are all detected (<!--r:g08.detected_total-->42):
<!--r:g08.fold_variants_detected-->27 are fold variants and the others are graph variants. Eight more variants, added in v0.5, are
reported apart and never summed with the 42.

The audit of v0.4 found and repaired a real verification weakness: the original
model and its property checker called the same `normal_ok` helper, so
weakening that shared helper weakened both the implementation and the test's
definition of correctness. The repaired oracle states the expected conditions
separately.

**These are logical reference-model results.** They are not simulation,
hardware validation, certification, or a physical robot safety proof. The paper
keeps three claims distinct: admission integrity, modeled physical
preservation, and application assurance. Each requires its own evidence.

The number 25 organises this edition. It is **not** claimed to be a complete or
mathematically minimal basis.

The 25 families are candidate requirement families.

---

## Compiler bound

The project sources are MIND. They are compiled by the public mindc 0.10.4 release, a Rust-hosted compiler. This is not a self-hosted toolchain.

Every program of this repository is built with `mindc build --backend native`
of that release. The SHA-256 of the compiler file is pinned on line 2 of
`mind_reference/expected/compiler.txt`, and gate G0 refuses to run on another
file.

---

## Quick start

Get the pinned `mindc` release and set `MINDC` to its absolute path (the
commands are in `mind_reference/README.md`, section Reproduce). From the
repository root:

```sh
cd mind_reference/gate && "$MINDC" build
target/debug/pr25gate "$MINDC"
```

The second command exits 0 only when every gate passes. The negative control
must exit nonzero:

```sh
target/debug/pr25gate "$MINDC" tree mind_reference/gate/fixtures/runner/wrong_output
```

`pr25gate "$MINDC" selftest` exits 0 only when each gate went red on its own
committed fixture or mutant (list: `mind_reference/gate/FIXTURES.txt`). The gate
runner is documented in `mind_reference/gate/README.md`.

---

## Gates

Each gate prints PASS or FAIL. The runner prints the totals and exits 0 only
when all gates pass. G0 is a precondition and is not counted.

| Gate | What it proves | What it does not prove |
|---|---|---|
| G0 | the compiler file is the pinned release | that the compiler is correct |
| G1 | each project passes `mindc check` and builds on the native backend | anything about behaviour |
| G2 | the model's `selfcheck` output equals `mind_reference/EXPECTED_OUTPUT.txt` line by line | more than the five recorded counts |
| G3 | <!--r:g03.runs-->10 runs give one output hash | determinism on another machine |
| G4 | two clean builds give the same bytes | equal bytes across compiler versions |
| G5 | the model and `spec/` give the same <!--r:g05.table00.records-->221,184 records for table 0, and the SHA-256 equals the digest pinned from the v0.4 Python baseline | more than a comparison with a second code shape: `spec/` is a transition table derived from the model and shares its state encoding |
| G6 | the same equality for the variants 1 to <!--r:g06.variant_files-->23 (<!--r:g06.tables-->23 tables), model against `spec/` only | the same bounds as G5 |
| G7 | `judge/` part A holds the 10 v0.4 properties by name on the full table: <!--r:g07.states-->3,078 states, <!--r:g07.transitions-->83,106 transitions; no hit on all <!--r:g05.table00.records-->221,184 records for the safety properties; from each state a NORMAL and a PROTECTIVE output stay reachable | that part A is third-party work: it shares the state encoding with the model |
| G8 | the <!--r:g08.detected_total-->42 variants of v0.4 are executed and detected; the <!--r:g08.graph_found-->15 graph variants with trace and property name; the 8 added variants 16 to 23 apart: <!--r:g08.g8b_observer-->7 are found by the history observer (part B), <!--r:g08.g8b_part_a-->0 by the 10 v0.4 properties | that the observer is complete: variant 22 is an over-restriction fault found only as a table difference; part B reads the event, the output and the nine condition bits, not the permit or the binding |
| G9 | the coupled mode (old oracle with the model's own helper) passes the omitted-required-set variant with <!--r:g09.coupled_states-->3,088 states and <!--r:g09.coupled_transitions-->83,376 transitions, and the judge rejects it | more than this one weakness |
| G10 | the fold has <!--r:g10.fold_states-->6 states and <!--r:g10.fold_transitions-->72 transitions; <!--r:g10.words-->271,453 words and <!--r:g10.positional-->302 positional cases equal `spec/`; the <!--r:g08.fold_variants_detected-->27 fold variants are detected by printed text; end-to-end admission over the words | that the words cover every case: the lengths are bounded |
| G11 | the malformed-input boundary: <!--r:g11.part1.records-->7,000 descriptor records and the range-refusal table equal the separately written `boundary_oracle/`; a committed mutated classifier is rejected | that the oracle has a different author: it is written apart from the classifier and shares the author and the state encoding |
| G12 | no function body is shared after token normalisation between model, spec, judge, boundary and boundary_oracle (<!--r:g12.shared-->0 shared); no equal file; no symlink | that two programs with different bodies are different in meaning |
| G13 | the source chain: received source, v0.4 source, the i64 token copy of the port, and the model; the model equals the port in all <!--r:g13.link3.tables-->16 tables | that the received source meant what it says: the chain is mechanical |
| G14 | per-source-file evidence: a second `--emit-evidence` gives the same bytes; `mindc verify` gives the result of its class; each trace hash equals the stored one | more than the IR body: the trace hash covers the IR body only |
| G15 | the counts in this file and in `mind_reference/README.md` equal `results/results.txt`; the banned words are absent; the compiler and oracle sentences are present | that the sentences are true: it checks the text against the stored numbers |
| G16 | the page data of the article: the five binary tables, the records of the artifact and <!--r:g16.states.checked-->3,078 states re-read from the exporter | the page itself |

`spec/` is a second code shape of a transition table that is derived from the
model. It shares its derivation and its state encoding with the model. `judge/` is the second view and has
two parts. Part A holds the 10 v0.4 properties by name and shares the state
encoding with the model. Part B is a history observer with rules from the
paper (sections 2.2, 3.1, 4.2, 4.4 and requirements PR-03 and PR-10); it reads
only the event, the output and the nine condition bits. No part is third-party
work.

The oracle is stated apart from the model's helper. It shares the state encoding and the author.

A GitHub workflow (`.github/workflows/verify.yml`) downloads the pinned mindc release, checks its SHA-256 against `mind_reference/expected/compiler.txt`, builds the gate runner, runs every gate, the gate selftest and the negative control; it needs only curl, sha256sum, tar, mindc and the gate runner.

---

## Results

`results/results.txt` holds every count of a full gate run, as plain
`key value` lines in byte order. The gate runner writes it
(`pr25gate "$MINDC" results-write`) and G15 compares each run with it. Each
count in this file and in `mind_reference/README.md` carries a marker (an HTML
comment that names its key) that G15 reads. `results/GATE_RUN.txt` holds the
receipts of the run.

The records of the model's data tables are also published as MAP records of a
mic@3 artifact. The trace hash covers the IR body only. The MAP records of an unsigned artifact are pinned by the SHA-256 of the file. The artifact is not signed.

---

## Versions

- **v0.4.0** (tag `v0.4.0`): the paper, the Verification Note and the Brief of
  v0.4, the Python reference model, and the MIND second implementation built
  through the MLIR route of mindc 0.10.4. Its results are the record of
  13 September 2026.
- **v0.5.0**: every check and every published number is produced by MIND
  programs built on the native backend of the public mindc 0.10.4 release. The
  new parts are `spec/`, `judge/`, `boundary/`, `boundary_oracle/`, `gate/`
  and `results/`. The v0.4 files stay as records.

---

## v0.4 result: two implementations, one model

The v0.4 comparison is a result of the v0.4.0 tag. The model was implemented in
Python (`reference_model/`) and in MIND (`mind_reference/`, same authors). Both
were run over the entire encoded transition relation (8,192 state encodings x
27 events = 221,184 transitions), and every record was compared individually:

```
221184/221184 transition records identical (8192 x 27)
```

The record is in `mind_reference/GATE_LOG.md` (recorded 2026-09-13). It is
evidence that the model's behaviour is a property of the specification rather
than of one language or one runtime. Both implementations have the same
authors, so it is not evidence against a shared reading of the specification,
and it is not third-party certification. The v0.5 gates use MIND only; the
v0.4 baseline digest is pinned in G5.

---

## Reference model — reproduce it yourself

The executable finite reference model is in `reference_model/`, published
byte-unchanged from the audited source.

```sh
cd reference_model
python3 pr25_model_check.py                        # original checker, unchanged
python3 pr25_verify.py --output verified.json # strengthened verifier
```

Python 3.10 or later. Standard library only, no dependencies. Do not pass `-O`:
the original module refuses optimized mode, because its checks are assertions.
A nonzero exit is a failed run, not an inconclusive pass.

`pr25_model_check.py` overwrites its adjacent `pr25_model_results.json`; run it
in a copy if you want to preserve the recorded bytes.

| File | What it is |
|---|---|
| `pr25_model_check.py` | Original checker, unchanged |
| `pr25_model_results.json` | Original recorded results |
| `pr25_verify.py` | v0.4 strengthened verifier (separately stated oracle) |
| `verified_results.json` | Executed v0.4 results |
| `ORIGINAL_README.md` | Historical source explanation |
| `README_v0.4.md` | v0.4 reference-model notes |

Source digests, as pinned in the Verification Note:

```
e5b69731fa56e4b0223a6c847c5a46cf23d834052d3b71403b37f3fb93311fe8  pr25_model_check.py
49f6c73b7cd35f9d7e90be91d4b632edfe83d71718cb554f80d418e532b8d710  pr25_model_results.json
f886e034955b6143cf6c3673363a8293814f25bde523d1ac5d5a1ac1187ac740  pr25_verify.py
```

These are integrity checks. They are not signatures, certification, or evidence
about the physical truth of any input.

**Interpreter note.** The Verification Note's run used CPython 3.13.5. The
recorded `verified_results.json` embeds that interpreter version, so a run on a
different supported interpreter reproduces every check and every count while
differing in that metadata field. The model counts do not depend on the
interpreter version.

---

## Reviewing this work

We welcome concrete counterexamples. A useful submission identifies:

- the operating profile and its assumptions
- the affected family, or the missing responsibility
- the initial state and the sequence of events
- the output or physical outcome that contradicts the claim

Please distinguish a flaw in the requirements from a violated assumption, an
implementation defect, or an inadequate validation argument.

**Counterexamples should improve the registry — not be forced into it.**

Open an issue.

---

## Scope

PR-25 is an implementation-neutral requirements proposal. It does not depend on
a particular product, provider, programming language or implementation design.
It is not a safety certificate, and no certification or endorsement by any cited
organisation is implied.

© 2026 STARGA, Inc. Documents released for public review and comment.
