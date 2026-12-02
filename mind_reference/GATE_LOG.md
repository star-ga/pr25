# Gate log — verbatim output

Historical record of the 2026-09-13 run with mind 0.10.2 (the sections before the 2026-11-26 entry). With mind 0.10.4 this source builds only through the MLIR route. The Provenance hashes are of the files at that run; later commits changed two of the listed files (the gate runner, and the opening sentence of the docstring of the comparison implementation), see `git log`.

Run 2026-09-13T20:20Z on x86-64 Linux (kernel 7.0.0), from a fresh anonymous
clone of the public repository.

Gates 4 and 5 were repaired in this revision after a review
demonstrated that both could pass without establishing their claim. See
"Falsifiability" below: each repaired gate was mutation- or fault-tested and
observed to go red.

## Provenance

```
compiler binary   sha256 390fa5792d707e7a7807b2243d9c5954e28d53ca2cc3e90dd91746ab6793fc53
compiler version  mind 0.10.2, features: mlir-build
source received   sha256 542532c9a03d5dc3006f33bea2fb1006bc4637eae270683d77b548186f93b265
source compiled   sha256 18bf2915a81e73b3166593254fefcb3d34e03bdc574ea7e1cd5fbfd04e8fba47
parity source     sha256 89e703c93803d95704db5c01b6e62dfecfffb6e0c8bf3d524d4919099632cb09
gate runner       sha256 3183d5fb50b0f71929ce1775e629d72b06dcf160e8b22c9d9109bbf03924b155
comparison impl   sha256 0d5cda7d9d4e9df78625f420593c11fb641ae037350df84c2a8814cfddce21a6
binary            sha256 b85bf2c9de888785851ece965d8f4167a2a039555c5f719c7e91d7c39412a585
target            x86-64 ELF PIE, glibc, 50280 bytes
```

The compiler binary hash pins the executable, not the compiler source commit
and dependency set required to reproduce it. `star-ga/mind` is a moving branch.
Rebuilding the toolchain from a clean environment is a stronger test than this.

## `verify/run_gates.sh`

```
== mindc ==
mind 0.10.2
core-ir=1.0
== GATE 1: check + native build ==
  PASS  reference builds natively (50280 bytes)
== GATE 2: output vs EXPECTED_OUTPUT.txt ==
  PASS  5/5 counts exact
== GATE 3: run-to-run determinism (10x) ==
  PASS  1 distinct output hash over 10 runs
== GATE 4: rebuild byte-identity ==
  PASS  byte-identical across clean rebuild (b85bf2c9de888785)
== GATE 5: cross-language parity, all 221,184 transition records ==
  PASS  221184/221184 transition records identical (8192 x 27)
== GATE 6: supplied comparison script ==
  PASS  check_compiled_output.sh

TOTALS: pass=6 fail=0
```

Exit status 0.

## Falsifiability

A gate that cannot fail is not a gate. Both repaired gates were tested by
injecting the defect they are meant to catch.

### Gate 5 — the reviewer's digest-cancelling counterexample

The previous revision compared one rolling checksum per side,
`h = (31*h + result + 7) mod 1e9+7`. Perturbing record *(state 8, event 0)* by
`+1` and record *(state 8, event 1)* by `-31` cancels exactly
(`31*(+1) + (-31) = 0`), so two different transcripts produced the same digest
and the gate passed. That exact mutation was injected into the MIND parity
source and the repaired gate run:

```
== GATE 5: cross-language parity, all 221,184 transition records ==
  FAIL  parity MISMATCH: 2 differing records
217,218c217,218
< 33
< 1
---
> 32
> 32

TOTALS: pass=5 fail=1
```

The gate goes red and names both differing records.

### Gate 4 — injected rebuild failure

The previous revision's cleanup removed `<proj>/target/target`, a path that
never exists, so the in-place rebuild reused a warm target directory and the
gate compared a hash to itself. A compiler stand-in was used to fail the
in-place rebuild while leaving the earlier executable on disk:

```
== GATE 4: rebuild byte-identity ==
INJECTED REBUILD CHECK FAILURE
BUILD FAILED for pr25ref (src/pr25_reference.mind)
```

Exit status 1. The runner aborts rather than accepting a stale binary. Against
the previous revision the same injection produced `TOTALS: pass=6 fail=0` and
exit status 0.

Note that the byte-identity *result* was unchanged by the repair: the rebuild
hash is `b85bf2c9de888785` both before and after. The binary was reproducible;
the old gate simply never established it.

## 2026-11-26: native exporter gate (`verify/run_native_export_gate.sh`)

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, archive SHA-256 `b887ddedaa03a5a5d7124456d4b433bce5782b66d9dacac58c9dcf9083dc8003`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`), native backend only. x86-64 Linux.

Command: `MINDC=<path>/mindc-0.10.4/mindc ./verify/run_native_export_gate.sh`

Result: TOTALS pass=7 fail=0, exit 0. The Python leg compares the per-variant lines (M, O, R, P) and the total lines (Q, C, X) of the exporter, 423 values. Verbatim output; the compiler progress lines that name a scratch folder are left out:

```
== mindc ==
mind 0.10.4
== GATE 1: check + build, native backend ==
  PASS  builds on the native backend (85683 bytes)
== GATE 2: two clean builds, byte-identical ==
  PASS  binaries equal (7a6614cf2c153b53)
== GATE 3: run, pinned output SHA-256, summary lines ==
  PASS  two runs exit 0, identical output
  PASS  output SHA-256 equals the pin (4b228f500b68f57d)
  PASS  first 5 lines equal EXPECTED_OUTPUT.txt (3078 / 83106 / 271453 / 302 / 42)
  PASS  summary lines 'X 27 15 6 42 33' and 'K 0' present
== GATE 4: Python leg, states, 83,106 transitions, per-variant lines, total lines ==
    ok   state list equals the Python reachable set (3078 states, ascending)
    ok   depth, parent state and parent event of every state equal the Python search (differences 0)
    ok   all 83106 (state, event) transition records equal the Python step (differences 0)
    ok   variants 1..15, M lines: separated oracle: states, transitions, found, property code, trace (bad: [])
    ok   variants 1..15, O lines: original checker: states, transitions, found, property code, trace (3,088 / 83,376 and no hit for 7..15) (bad: [])
    ok   variants 1..15, R lines: records that differ from the baseline (bad: [])
    ok   variants 1..15, P lines: first property hit per transition, 11 property counts (bad: [])
    ok   total lines Q 1..11: first-hit variants and hit transitions per property equal the Python sums
    ok   fold variants: 27 listed, all detected, as in the Python model
    ok   total line C: states, transitions, events, graph variants, fold variants, variants equal the Python counts
    ok   X line equals the Python counts (fold, separated, original, totals)
    ok   every graph variant has a separated-oracle hit
compared values (per-variant and total lines): 423
  PASS  Python leg: every compared item equal

TOTALS: pass=7 fail=0
```

Mutation check of the Python leg, on scratch copies of the repository. Each change was made in `model/src/variants.mind`, one at a time; the gate exits 1 and the Python leg names the line kind:

- one `P` value of variant 3 raised by 1: `FAIL variants 1..15, P lines: ... (bad: [3])`
- the `R` value of variant 9 raised by 1: `FAIL variants 1..15, R lines: ... (bad: [9])`
- the total `Q` value of property 4 raised by 1: `FAIL total lines Q 1..11: ...`

## 2026-11-26: pack gate (`verify/run_pack_gate.sh`)

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`), native backend only, for the exporter and the packer. x86-64 Linux. The gate runs no node and no python.

Command: `MINDC=<path>/mindc-0.10.4/mindc ./verify/run_pack_gate.sh`

Result: `TOTALS: pass=23 fail=0`, exit 0. Gate 4 runs eleven refusal cases (bad input, and a closed fd 0 or fd 7) and checks each error code 1 to 9 at least once. Packer binary (`model/pack`, `pr25pack`): 25,760 bytes, SHA-256 `3fef2d54392dfc5876c270a3f179ef1b3573f1b8850321616823dbb3c4b689f4` (two clean builds equal). The five files equal the pins in `model/pack/PACK_SHA256SUMS.txt`. Verbatim output; the compiler progress lines that name a scratch folder are left out:

```
== mindc ==
mind 0.10.4
== GATE 1: exporter and packer, check + build, native backend, twice each ==
  PASS  exporter: two clean native builds, equal binaries (85683 bytes, 7a6614cf2c153b53)
  PASS  packer: two clean native builds, equal binaries (25760 bytes, 3fef2d54392dfc58)
== GATE 2: run the exporter, pinned output SHA-256 ==
  PASS  exporter exits 0
  PASS  output SHA-256 equals the pin (4b228f500b68f57d)
== GATE 3: pack, five files against PACK_SHA256SUMS.txt ==
  PASS  packer exits 0
  PASS  the pinned list holds 5 files
states.u16le.bin: OK
depth.u8.bin: OK
flags.u8.bin: OK
parent.u16le_u8.bin: OK
transitions.u16le.bin: OK
  PASS  sha256sum -c: all five files equal the pins
  PASS  states.u16le.bin is 6156 bytes
  PASS  depth.u8.bin is 3078 bytes
  PASS  flags.u8.bin is 3078 bytes
  PASS  parent.u16le_u8.bin is 9234 bytes
  PASS  transitions.u16le.bin is 166212 bytes
== GATE 4: the packer refuses each kind of bad input with its own error code ==
  PASS  last 100 lines removed: exit 4, pr25pack: error 4 line 0
  PASS  two spaces in line S 7: exit 3, pr25pack: error 3 line 13
  PASS  C line repeated: exit 4, pr25pack: error 4 line 6262
  PASS  C line says 3077 states: exit 5, pr25pack: error 5 line 0
  PASS  line S 5 one number short: exit 6, pr25pack: error 6 line 11
  PASS  line T 2 one value short: exit 7, pr25pack: error 7 line 3086
  PASS  line T 0 next index 3078: exit 7, pr25pack: error 7 line 3084
  PASS  C line says 83105 transitions: exit 8, pr25pack: error 8 line 0
  PASS  input over 8 MiB: exit 2, pr25pack: error 2 line 0
  PASS  fd 0 closed: exit 1, pr25pack: error 1 line 0
  PASS  fd 7 closed: exit 9, pr25pack: error 9 line 0

TOTALS: pass=23 fail=0
```

## 2026-11-26: artifact gate (`verify/run_artifact_gate.sh`)

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`). x86-64 Linux. The gate runs no node and no python.

Command: `MINDC=<path>/mindc-0.10.4/mindc ./verify/run_artifact_gate.sh`

Result: `TOTALS: pass=21 fail=0`, exit 0. Artifact `pr25.mic3`: 101,641 bytes, SHA-256 `cc69f21c943bc10f384660fa647b9496e2698161da73356b1fdd1dae778013e3`; plain body 9,461 bytes; MAP 92,180 bytes, 1,254 entries (6 of the compiler, 1,248 under `ga.star.pr25.`). The trace hash covers the IR body only; the records are pinned by the file SHA-256. Verbatim output:

```
== mindc ==
mind 0.10.4
== GATE 1: records.txt form ==
  PASS  ends with a line feed
  PASS  1248 lines, each 'ga.star.pr25.<key>=<value>' (no empty line)
  PASS  no carriage return
  PASS  keys unique and in byte order
  PASS  line count equals namespace_entries of ARTIFACT_FACTS.txt
== GATE 2: two clean builds, byte-identical ==
  PASS  artifacts equal (101641 bytes) and bodies equal
== GATE 3: SHA-256 pins ==
pr25.mic3: OK
pr25.body.mic3: OK
  PASS  pr25.mic3 and pr25.body.mic3 equal ARTIFACT_SHA256SUMS.txt
  PASS  the pinned list holds 2 files
== GATE 4: mindc verify, trace hash ==
  PASS  mindc verify exits 0 and prints 'trace_hash_valid: yes'
  PASS  trace hash equals ARTIFACT_FACTS.txt (993a9ac50b9c7133)
  PASS  trace hash equals the SHA-256 of the plain body (kind mic3-bytes)
  PASS  mindc inspect exits 0 and prints 'attested: YES'
== GATE 5: plain body is the first part, MAP at the offset ==
  PASS  the first 9461 bytes of the artifact equal the plain body
  PASS  byte at offset 9461 is 0x4D (MAP sentinel)
  PASS  sizes equal the facts: artifact 101641, body = MAP offset 9461, MAP 92180
== GATE 6: the MAP holds every line of records.txt ==
  PASS  'ga.star.pr25.' occurs 1248 times in the MAP part, once per line of records.txt
  PASS  the build with no records has the same body and 6 compiler entries
  PASS  MAP entry count 6 + 1248 = 1254 equals the facts
  PASS  the artifact equals body + 0x4D + count + the 6 compiler entries + one string entry per line, in line order
  PASS  one record changed by one character: a different artifact SHA-256
  PASS  the same change leaves the trace hash unchanged: the records are pinned by the file SHA-256, not by the trace hash

TOTALS: pass=21 fail=0
```

Mutation proofs, each in a scratch copy, every one red (exit 1); the unmutated copy is green (`TOTALS: pass=21 fail=0`):

- one character of one record value changed: `FAIL  sha256sum -c: a file differs from its pin`
- one record line removed: `FAIL  1247 lines, facts say 1248`
- one hex digit of the artifact pin changed: `FAIL  sha256sum -c: a file differs from its pin`
- a record `evidence_chain.x=1` added: the compiler refuses it, ``mindc: error[emit-evidence]: application evidence key `evidence_chain.x` uses the reserved `evidence_chain.` namespace``, and `FAIL  build a: mindc refused the records`
- one token of `model/src/model.mind` changed (`while i < 9` to `while i < 8`): `FAIL  trace hash '967d2a9051b0f71ce8328f1d2bd4514344758e656a31077b1227f75bfd076cd0' differs from the facts`

## 2026-11-27: model modes, variants 16 to 23, fixture trees

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`). x86-64 Linux. The tree of commit f05d537 (the model files of this entry), from a fresh clone.

Exporter binary (`model`, `pr25export`): 108,718 bytes, SHA-256 `bf27469b5e351676e459ec4d585b5cd1272170bfd50eff1a5db24f3ee8f7b921` (two clean builds equal). No-argument output unchanged: SHA-256 `4b228f500b68f57d2f5f773527f9933fdf7225ee4f0b995604f55bdaf4d954b6`.

| Command | Result |
|---|---|
| `MINDC=<path>/mindc-0.10.4/mindc ./verify/run_native_export_gate.sh` | `TOTALS: pass=7 fail=0`, exit 0 |
| `MINDC=<path>/mindc-0.10.4/mindc ./verify/run_pack_gate.sh` | `TOTALS: pass=23 fail=0`, exit 0 |
| `MINDC=<path>/mindc-0.10.4/mindc ./verify/run_artifact_gate.sh` | `TOTALS: pass=21 fail=0`, exit 0 |
| `model/target/debug/pr25export selfcheck` | the 5 lines of `EXPECTED_OUTPUT.txt`, exit 0 |
| `pr25export table K`, K 0..15 | SHA-256 equal to rows `f.0` to `f.15` of `expected/w0_digests.txt` (table 0 = row `c`) |
| `pr25export coupled 9` | `PASS 3088 83376`, exit 0 |
| `pr25export rdiff K`, K 16..23 | `R 16 36 18`, `R 17 2044 2044`, `R 18 4 4`, `R 19 1030 1030`, `R 20 36 18432`, `R 21 2 2`, `R 22 2 2`, `R 23 58 58` |
| `pr25export range` | 201 lines, last `T 104 104`, exit 0 |

The artifact `pr25.mic3` is built from the new `model/src/model.mind`: 103,903 bytes, SHA-256 `37def79bccad49a16b2b586fad018322b403717e7f36bbe99d5cd7cdfa73a1a7`; plain body 11,723 bytes (trace hash `580a9a5ef7c4a6c5da30336cdf02c41d7bb907136013a56881373f8ff3b3989b`); MAP 92,180 bytes, 1,254 entries (6 of the compiler, 1,248 under `ga.star.pr25.`).

Each check of a mode can fail: every tree under `gate/fixtures/model/` builds and exits nonzero in its mode (`expected/model_additions.txt` names each change).

| Tree | Mode | Exit | Last line |
|---|---|---|---|
| skip_witness | selfcheck | 2 | `41` |
| skip_witness_empty | selfcheck | 2 | `41` |
| no_range_fold | range | 1 | `T 104 14` |
| guard_eight_conditions | selfcheck | 1 | `-1` |
| invalidation_keeps_binding | selfcheck | 1 | `-1` |
| start_accepts_consumed | selfcheck | 1 | `-1` |
| fold_accepts_empty | selfcheck | 1 | `-1` |
| fold_stale_as_pass | selfcheck | 1 | `-1` |

Artifact gate, verbatim output:

```
== mindc ==
mind 0.10.4
== GATE 1: records.txt form ==
  PASS  ends with a line feed
  PASS  1248 lines, each 'ga.star.pr25.<key>=<value>' (no empty line)
  PASS  no carriage return
  PASS  keys unique and in byte order
  PASS  line count equals namespace_entries of ARTIFACT_FACTS.txt
== GATE 2: two clean builds, byte-identical ==
  PASS  artifacts equal (103903 bytes) and bodies equal
== GATE 3: SHA-256 pins ==
pr25.mic3: OK
pr25.body.mic3: OK
  PASS  pr25.mic3 and pr25.body.mic3 equal ARTIFACT_SHA256SUMS.txt
  PASS  the pinned list holds 2 files
== GATE 4: mindc verify, trace hash ==
  PASS  mindc verify exits 0 and prints 'trace_hash_valid: yes'
  PASS  trace hash equals ARTIFACT_FACTS.txt (580a9a5ef7c4a6c5)
  PASS  trace hash equals the SHA-256 of the plain body (kind mic3-bytes)
  PASS  mindc inspect exits 0 and prints 'attested: YES'
== GATE 5: plain body is the first part, MAP at the offset ==
  PASS  the first 11723 bytes of the artifact equal the plain body
  PASS  byte at offset 11723 is 0x4D (MAP sentinel)
  PASS  sizes equal the facts: artifact 103903, body = MAP offset 11723, MAP 92180
== GATE 6: the MAP holds every line of records.txt ==
  PASS  'ga.star.pr25.' occurs 1248 times in the MAP part, once per line of records.txt
  PASS  the build with no records has the same body and 6 compiler entries
  PASS  MAP entry count 6 + 1248 = 1254 equals the facts
  PASS  the artifact equals body + 0x4D + count + the 6 compiler entries + one string entry per line, in line order
  PASS  one record changed by one character: a different artifact SHA-256
  PASS  the same change leaves the trace hash unchanged: the records are pinned by the file SHA-256, not by the trace hash

TOTALS: pass=21 fail=0
```

## 2026-11-27: native gate runner (`gate/`, `pr25gate`), selftest and equality receipt

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`), native backend only. x86-64 Linux. The tree of commit 37e3e9c, from a fresh clone. No MLIR run.

| Command (in `mind_reference/gate`, after `"$MINDC" build`) | Result |
|---|---|
| `target/debug/pr25gate "$MINDC"` | `TOTALS: pass=4 fail=0`, exit 0 |
| `target/debug/pr25gate "$MINDC" selftest` | `SELFTEST: lines=17 held=17 failed=0`, exit 0 |
| `target/debug/pr25gate "$MINDC" tree mind_reference/gate/fixtures/runner/wrong_output` | `TOTALS: pass=3 fail=1`, exit 1 (the negative control) |
| `target/debug/pr25gate /proc/self/exe` and `target/debug/pr25gate /nonexistent/mindc` | `TOTALS: pass=0 fail=4`, exit 1 (a wrong compiler file) |
| the gate program of `fixtures/runner/gate_removed`, built and run on its own root | `  FAIL  no result`, `TOTALS: pass=3 fail=1`, exit 1 |
| `target/debug/pr25gate "$MINDC" unit` | `unit: pass=21 fail=0`, exit 0 |
| each command above under `env -i PATH=/nonexistent` | the same results |

A copy of the tree with the fixture folder `fixtures/model/fold_stale_as_pass` removed: `selftest` exits 1 (`SELFTEST: lines=17 held=16 failed=1`).

Equality receipt against W0(h), row h of `expected/w0_digests.txt` (the 221,184 records of gate 5 of the last v0.4 run, built through the MLIR route; its gate 2 compared the five counts with `EXPECTED_OUTPUT.txt`). Verbatim, the last two lines of the first command:

```
RECEIPT W0(h): counts 3078 83106 271453 302 42, table 0 records 221184, sha256 075d0205e91f03ea7ffa439c2f5d96f37f4469bd3bc058aa6b5e43a52502e417: equal to mind_reference/EXPECTED_OUTPUT.txt and row h of mind_reference/expected/w0_digests.txt
TOTALS: pass=4 fail=0
```

The receipt is a record, not a gate. In a copy with one digit of row h changed, the line ends with `differs from mind_reference/EXPECTED_OUTPUT.txt or row h of mind_reference/expected/w0_digests.txt`, and the exit status stays 0.

## 2026-11-27: gate table G1 to G7 and G11 to G14 on the joined tree

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`), native backend only. x86-64 Linux. The tree of commit 82820887953f3c3f185491f15f62f5b349b04ebe, from a fresh clone. No MLIR run.

| Command | Result |
|---|---|
| `"$MINDC" check` and `"$MINDC" build --backend native` in each folder of `gate/PROJECTS.txt` (model, model/pack, gate, boundary, boundary_oracle, spec, judge, v04port) | exit 0 each |
| `target/debug/pr25gate "$MINDC"` | `TOTALS: pass=10 fail=1`, exit 1: G1 to G7, G11, G13 and G14 PASS, G12 FAIL |
| `target/debug/pr25gate "$MINDC" selftest` | `SELFTEST: lines=45 held=30 failed=15`, exit 1 |
| `target/debug/pr25gate "$MINDC" tree mind_reference/gate/fixtures/runner/wrong_output` | `TOTALS: pass=4 fail=7`, exit 1 (the negative control) |
| `target/debug/pr25gate "$MINDC" unit` | `unit: pass=21 fail=0`, exit 0 |
| `target/debug/pr25judge observer rules/observer.tbl` (in `judge`) | `O 14 rows 3 sets`, exit 0 |
| `verify/run_native_export_gate.sh`, `verify/run_pack_gate.sh`, `verify/run_artifact_gate.sh` | `TOTALS: pass=7 fail=0`, `TOTALS: pass=23 fail=0`, `TOTALS: pass=21 fail=0`, exit 0 each |

The receipt line of the first command:

```
RECEIPT W0(h): counts 3078 83106 271453 302 42, table 0 records 221184, sha256 075d0205e91f03ea7ffa439c2f5d96f37f4469bd3bc058aa6b5e43a52502e417: equal to mind_reference/EXPECTED_OUTPUT.txt and row h of mind_reference/expected/w0_digests.txt
```

G12 FAIL, verbatim:

```
  FAIL  shared function body: mind_reference/boundary_oracle/src/list.mind lst_is_digit = mind_reference/judge/src/table.mind tb_is_digit
  FAIL  356 file pairs of two projects: 1 with the same SHA-256 or a shared function body
```

The selftest is not green. Its open points: the 13 `wait` lines of the G12 and G13 pair folders are refused, because G12 and G13 are now in the gate table and no other line form names a folder or a file that a gate reads on every run; `lint/renamed_copy` fails G1 (its second file has another layout on purpose, and `mindc check` refuses an unformatted file); `runner/good` fails the `all` line (the tree has no spec, judge, boundary, boundary_oracle, v04port or evidence); 47 entries of the fixture folders have no line (40 files of `fixtures/judge`, `spec/one_row`, `lint/PAIRS.txt`, `tokendiff/PAIRS.txt`, `tokendiff/empty_operand`, `tokendiff/list_r_tag`, `tokendiff/side_a_differs`, `boundary/README.md`); coverage has no held line for `all`, G5, G6 and G7. Each other line holds, the red tree lines of G11, G12, G13 and G14 included.

## 2026-11-27: gate table G1 to G7 and G11 to G14 green, selftest green

Compiler: the public mindc 0.10.4 release (`mind 0.10.4`, compiler binary SHA-256 `eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502`), native backend only. x86-64 Linux. The tree of commit 91af7f2f3329ff3f2b1c7dc898e1534b9fdfa189, from a fresh clone. No MLIR run.

| Command | Result |
|---|---|
| `"$MINDC" check` and `"$MINDC" build --backend native` in each folder of `gate/PROJECTS.txt` (model, model/pack, gate, boundary, boundary_oracle, spec, judge, v04port) | exit 0 each |
| `target/debug/pr25gate "$MINDC"` | `TOTALS: pass=11 fail=0`, exit 0: G1 to G7 and G11 to G14 PASS |
| `target/debug/pr25gate "$MINDC" selftest` | `SELFTEST: lines=98 held=98 failed=0`, exit 0; `  PASS  92 entries, each the path of a line`; each coverage line PASS |
| `target/debug/pr25gate "$MINDC" tree mind_reference/gate/fixtures/runner/wrong_output` | `TOTALS: pass=4 fail=7`, exit 1 (the negative control) |
| `target/debug/pr25gate "$MINDC" unit` | `unit: pass=21 fail=0`, exit 0 |
| `verify/run_native_export_gate.sh`, `verify/run_pack_gate.sh`, `verify/run_artifact_gate.sh` | `TOTALS: pass=7 fail=0`, `TOTALS: pass=23 fail=0`, `TOTALS: pass=21 fail=0`, exit 0 each |

The receipt line of the first command:

```
RECEIPT W0(h): counts 3078 83106 271453 302 42, table 0 records 221184, sha256 075d0205e91f03ea7ffa439c2f5d96f37f4469bd3bc058aa6b5e43a52502e417: equal to mind_reference/EXPECTED_OUTPUT.txt and row h of mind_reference/expected/w0_digests.txt
```

G12 on this tree, verbatim:

```
  PASS  356 file pairs of two projects: 0 with the same SHA-256 or a shared function body
```

The list mode of the boundary oracle now puts each byte into one class in the step of its one scan, so the oracle has no separate digit test. Its 7,000 descriptor records, its hand cases and the corpus cases give the same results as before. The selftest has three new line forms: `. all pass - -` (the full gate table on the repository root), `control` (a red control that a gate runs in every run of itself, named by a PASS line of that gate on the repository root) and `data` (a path that a gate reads; it counts for no gate). G7 names its judge fixtures by count only, so they have `data` lines, and the tree `fixtures/runner/judge_red` holds the red coverage of G7.

## 2026-11-28: gate table G1 to G9 and G11 to G15 on the joined wave 3a tree

Run on a fresh clone of the joined head, with the release compiler `mind 0.10.4` on the native backend. G15 is expected to fail on the repository root until the documents are rewritten.

| Command | Result |
|---|---|
| `"$MINDC" check` and `"$MINDC" build --backend native` in each folder of `gate/PROJECTS.txt` (G1) | exit 0 each, `PASS G1` |
| `target/debug/pr25gate "$MINDC"` | `TOTALS: pass=13 fail=1`: G1 to G9 and G11 to G14 PASS; G15 FAIL with exactly six findings (the Note file, the MAP sentence in three files, the compiler sentence and the oracle sentence in README.md) |
| `target/debug/pr25gate "$MINDC" selftest` | `SELFTEST: lines=118 held=118 failed=0`, exit 0 |
| `target/debug/pr25gate "$MINDC" tree mind_reference/gate/fixtures/runner/wrong_output` | `TOTALS: pass=4 fail=10`, exit 1 (the negative control) |
| `verify/run_native_export_gate.sh`, `verify/run_pack_gate.sh`, `verify/run_artifact_gate.sh` | `TOTALS: pass=7 fail=0`, `TOTALS: pass=23 fail=0`, `TOTALS: pass=21 fail=0`, exit 0 each |

The receipt line of the first command:

```
RECEIPT W0(h): counts 3078 83106 271453 302 42, table 0 records 221184, sha256 075d0205e91f03ea7ffa439c2f5d96f37f4469bd3bc058aa6b5e43a52502e417: equal to mind_reference/EXPECTED_OUTPUT.txt and row h of mind_reference/expected/w0_digests.txt
```

## 2026-11-28 wave 3b join (gate G10 registered, 16 gates)

Head before this entry: 10336ff8f78caa57f0a8861554f309939cd543bb. Full gate on a copy of the committed tree (compiler mind 0.10.4, native backend):

```
PASS G10
FAIL G15
TOTALS: pass=15 fail=1
```

G15 fails as ruled until the documents are rewritten. `pr25gate <mindc> selftest`, exit status 0:

```
SELFTEST: lines=135 held=135 failed=0
```

Red runs of G10 on a copy of the tree with the fixture as the model (the line form of FIXTURES.txt holds these two as data):

```
gate/fixtures/model/write_inverted: FAIL  words: lines model 0, spec 271453; mismatches r1 271453, r2 271453 (TOTALS: pass=12 fail=4)
gate/fixtures/model/e2e_swap: FAIL  end to end: lines model 271453, spec 271453, NORMAL differs from the admission on 1365 words (TOTALS: pass=13 fail=3)
```

Older gates: run_native_export_gate.sh TOTALS: pass=7 fail=0; run_pack_gate.sh TOTALS: pass=23 fail=0; run_artifact_gate.sh TOTALS: pass=21 fail=0. Fixture tree runner/wrong_output: exit status 1.

## 2026-11-28 modes sums-write, sums, links, claims (not gates: the gate table keeps 16 gates)

Head before this entry: b236bd5 (base 8a32840d6828f31f833ba230f010a0b8ef04b3c0). Compiler mind 0.10.4, native backend. The four modes are in `mind_reference/gate/src/sums.mind`, `links.mind` and `claims.mind`; their red and good fixtures are in `mind_reference/gate/fixtures/sums`, `links` and `claims`. Results on the fixtures (each case from `mind_reference/gate`):

```
sums fixtures/sums/good        rc 0   PASS  sums: 4 lines, hashes and byte order equal
sums fixtures/sums/bad_hash    rc 1   FAIL  sums: SHA256SUMS.txt line 3 differs from the text of sums-write
sums fixtures/sums/bad_order   rc 1   FAIL  sums: SHA256SUMS.txt line 2 differs from the text of sums-write
sums fixtures/sums/bad_missing rc 1     cannot read gone.txt
sums fixtures/sums/bad_dotdot  rc 1     refused: SHA256SUMS.txt line 1: the path is not a name below the folder
links fixtures/links/good      rc 0   PASS  links: every relative link names a listed file
links fixtures/links/bad       rc 1   README.md:3: dead link docs/missing.md
links fixtures/links/bad_up    rc 1   README.md:2: dead link ../outside.md
claims fixtures/claims/good words.txt  rc 0   PASS  claims: no hit
claims fixtures/claims/bad words.txt   rc 1   hit.txt:3: zorblax
```

On the repository root the committed SHA256SUMS.txt is not in byte order yet, so `sums` exits 1 at line 3 (`./mind_reference/docs/CHANGES_TO_SOURCE.md` against `./PR25_Public_Brief_v0.4.pdf`). On a copy of the committed tree, `sums-write` writes 842 lines, `sums` then exits 0, and `sha256sum -c SHA256SUMS.txt` exits 0. `links` on the root: 16 Markdown files read, 0 relative links, no dead link. The gate evidence of the three new source files (`EVIDENCE_FILES.txt`, `evidence-write`, `results-write`) is a join step: with it, the full gate gives `TOTALS: pass=15 fail=1` (G15 only) and `selftest` exits 0 with `SELFTEST: lines=149 held=149 failed=0`.

## 2026-11-28 wave 4 join (modes sums-write, sums, links, claims; documents, Note v0.5, workflow, model comment)
Joined tree, full gate on a clean copy of the committed tree: `TOTALS: pass=16 fail=0` (G1 to G16; G15 passes on the repository root now that the README files and the Note v0.5 are written).
`selftest`: `SELFTEST: lines=148 held=148 failed=0`.
`tree fixtures/runner/wrong_output`: rc 1, `FAIL  model selfcheck: exit 0, output (<) differs from mind_reference/EXPECTED_OUTPUT.txt (>)`.
Older gates: run_native_export_gate.sh `TOTALS: pass=7 fail=0`, run_pack_gate.sh `TOTALS: pass=23 fail=0`, run_artifact_gate.sh `TOTALS: pass=21 fail=0`.
All 8 projects of PROJECTS.txt: `mindc check` rc 0 and `mindc build --backend native` rc 0.
