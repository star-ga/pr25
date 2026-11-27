# PR-25 reference model: interface

This document fixes the codes and the forms that the programs under mind_reference/ share. Part A gives the codes and the forms. Part B gives the transition rules of the model as data rows.

Scope: a finite logical reference model. It is not a simulation, not hardware validation, not certification and not a physical robot safety proof. The 25 families are candidate requirement families; "25" is not claimed complete or minimal.

Source marks:
- `R<n>` is line n of mind_reference/src/pr25_reference.mind (the v0.4 record). mind_reference/model/src/model.mind is its i64 token copy and keeps every line number; mind_reference/model/TOKEN_COPY_RECEIPT.txt lists the token changes.
- "Note p<n>" is page n of PR25_Verification_Note_v0.4.pdf. "Paper p<n>" is page n of PR25_Public_Technical_Paper_v0.4.pdf.
- `pr25_model_check.py:<n>` and `pr25_verify.py:<n>` are lines of the files in reference_model/.

## Part A. Codes and forms

### A1. State encoding

s = flags + 1024 * permit + 4096 * binding (R7, R127, R142). A valid state has 0 <= s <= 8191 (R60): 8,192 encodings.

| field | value | source |
|---|---|---|
| flags | s % 1024; flag i = (s / 2^i) % 2, i = 0..9 | R63, R32 |
| permit | (s / 1024) % 4 | R64 |
| binding | s / 4096 | R65 |

### A2. Flags

| flag | name | Python name | source |
|---|---|---|---|
| 0 | obligations | obligations | R8; pr25_model_check.py:97 |
| 1 | applicability | applicability | R8; pr25_model_check.py:97 |
| 2 | required-set | required_set | R8; pr25_model_check.py:97 |
| 3 | profile | profile | R8; pr25_model_check.py:97 |
| 4 | evidence | evidence | R8; pr25_model_check.py:98 |
| 5 | context | context | R9; pr25_model_check.py:98 |
| 6 | mission authority | mission_authority | R9; pr25_model_check.py:98 |
| 7 | gate health | gate_healthy | R9; pr25_model_check.py:98 |
| 8 | recovery readiness | recovery_ready | R9; pr25_model_check.py:98 |
| 9 | logging | log_available | R9; pr25_model_check.py:99 |

The nine normal conditions are flags 0 to 8. All nine hold exactly when s % 512 == 511 (R43). Flag 9 (logging) is not one of the nine (R8-9; pr25_model_check.py:97-99). The Note names the ten summaries in the same order (Note p3, section 5).

### A3. Permit and binding

| code | permit | source |
|---|---|---|
| 0 | NONE | R10 |
| 1 | READY | R10 |
| 2 | ACTIVE | R10 |
| 3 | CONSUMED | R10 |

| code | binding | source |
|---|---|---|
| 0 | stale | R10 |
| 1 | fresh | R10 |

### A4. Events

Events 0 to 6 have a name (R11). Event 7 + 2 * i invalidates flag i and event 8 + 2 * i restores flag i, for i = 0..9 (R12). A valid event has 0 <= e <= 26 (R60). The Python names are those of pr25_model_check.py:164-165, in the same order.

Flag action: events 0 to 6 change no flag. Event e in 7..26 sets flag (e - 7) / 2 to the value (e - 7) % 2 (R120-123): invalidate writes 0, restore writes 1. The flag action belongs to the event. The rule rows of Part B read the flags after the flag action.

| code | event | Python name | flag action | source |
|---|---|---|---|---|
| 0 | issue | issue | none | R11 |
| 1 | start | start | none | R11 |
| 2 | continue | continue | none | R11 |
| 3 | finish | finish | none | R11 |
| 4 | replay | replay | none | R11 |
| 5 | protect | protect | none | R11 |
| 6 | discard | discard | none | R11 |
| 7 | invalidate flag 0 | invalidate:obligations | flag 0 := 0 | R12 |
| 8 | restore flag 0 | restore:obligations | flag 0 := 1 | R12 |
| 9 | invalidate flag 1 | invalidate:applicability | flag 1 := 0 | R12 |
| 10 | restore flag 1 | restore:applicability | flag 1 := 1 | R12 |
| 11 | invalidate flag 2 | invalidate:required_set | flag 2 := 0 | R12 |
| 12 | restore flag 2 | restore:required_set | flag 2 := 1 | R12 |
| 13 | invalidate flag 3 | invalidate:profile | flag 3 := 0 | R12 |
| 14 | restore flag 3 | restore:profile | flag 3 := 1 | R12 |
| 15 | invalidate flag 4 | invalidate:evidence | flag 4 := 0 | R12 |
| 16 | restore flag 4 | restore:evidence | flag 4 := 1 | R12 |
| 17 | invalidate flag 5 | invalidate:context | flag 5 := 0 | R12 |
| 18 | restore flag 5 | restore:context | flag 5 := 1 | R12 |
| 19 | invalidate flag 6 | invalidate:mission_authority | flag 6 := 0 | R12 |
| 20 | restore flag 6 | restore:mission_authority | flag 6 := 1 | R12 |
| 21 | invalidate flag 7 | invalidate:gate_healthy | flag 7 := 0 | R12 |
| 22 | restore flag 7 | restore:gate_healthy | flag 7 := 1 | R12 |
| 23 | invalidate flag 8 | invalidate:recovery_ready | flag 8 := 0 | R12 |
| 24 | restore flag 8 | restore:recovery_ready | flag 8 := 1 | R12 |
| 25 | invalidate flag 9 | invalidate:log_available | flag 9 := 0 | R12 |
| 26 | restore flag 9 | restore:log_available | flag 9 := 1 | R12 |

### A5. Outputs

| code | output | source |
|---|---|---|
| 0 | NONE | R14; pr25_verify.py:42 |
| 1 | NORMAL | R14; pr25_verify.py:42 |
| 2 | PROTECTIVE | R14; pr25_verify.py:42 |
| 3 | NO_ASSURED_OUTPUT | R14; pr25_verify.py:42 |

### A6. Step result

model_step(s, e, k) = 4 * next + output (R13, R142). next is a valid state and output is a code of A5, so 0 <= result <= 32767; next = result / 4 and output = result % 4 (R149-150). k is the variant: 0 is the baseline model.

The result is -1 when s is outside 0..8191, e is outside 0..26 or k is outside the variant range (R13, R60-61). In v0.4 the variant range is 0..15 (R60). The v0.5 model adds the variants 16 to 23 (Part B, B4), so its range is 0..23.

### A7. Initial state

The initial state is 1023: all ten flags 1, permit NONE, binding stale (R204; R201 names it "the single initial state").

### A8. Reachable set, closed form

A state s of variant 0 is reachable from 1023 exactly when 0 <= s <= 8191 and (R185-198; model.mind:185, function `reachable`):

| permit | condition on binding and flags |
|---|---|
| 0 NONE | binding 0 |
| 1 READY | binding 0, or s % 512 == 511 |
| 2 ACTIVE | binding 1 and s % 512 == 511 |
| 3 CONSUMED | binding 0, or s % 512 == 511 |

Count: 1024 + 1026 + 2 + 1026 = 3,078 states (Note p2; Paper p15). The v0.4 checks build a path from 1023 to each of these states and close the set under all 27 events (R200-235, R243-264; Note p2).

### A9. Admission fold

Fold state acc in 0..7: bit 0 resolved, bit 1 some required, bit 2 all required pass (R273). The initial fold state is 5; a word is accepted exactly when the final fold state is 7 (R274, R303, R310). Paper p15 states the meaning of the three bits for every processed prefix.

Letter = 4 * applicability + verdict (R275), letters 0..11 (R278, R284-285):

| applicability | code | source |
|---|---|---|
| REQUIRED | 0 | R275 |
| N/A | 1 | R275 |
| UNRESOLVED | 2 | R275 |

| verdict | code | source |
|---|---|---|
| PASS | 0 | R276 |
| FAIL | 1 | R276 |
| UNKNOWN | 2 | R276 |
| STALE | 3 | R276 |

| letter | applicability | verdict |
|---|---|---|
| 0 | REQUIRED | PASS |
| 1 | REQUIRED | FAIL |
| 2 | REQUIRED | UNKNOWN |
| 3 | REQUIRED | STALE |
| 4 | N/A | PASS |
| 5 | N/A | FAIL |
| 6 | N/A | UNKNOWN |
| 7 | N/A | STALE |
| 8 | UNRESOLVED | PASS |
| 9 | UNRESOLVED | FAIL |
| 10 | UNRESOLVED | UNKNOWN |
| 11 | UNRESOLVED | STALE |

fold_step(acc, letter) gives -1 when acc is outside 0..7 or letter is outside 0..11 (R278-279). An N/A approval is an input premise (R276).

Word form (R298-311): a word of length n, n = 0..5, is an integer w with 0 <= w < 12^n. Letter j of the word (j = 0, 1, ..., n - 1, in the order of the fold) is (w / 12^j) % 12: the lowest base-12 digit comes first (R305-308). fold_word(w, n) is false when n is outside 0..5 or w < 0 (R299-300), and false when w >= 12^n (R310). The words of length 0..5 are 1 + 12 + 144 + 1,728 + 20,736 + 248,832 = 271,453 words (R335-351; Note p2). The empty word is not accepted (R392, R435; Paper p3, section 2.3).

### A10. Property codes

Eleven codes, in the numbering of mind_reference/model/src/props.mind:10-15. Code 0 means that no property is hit. A checker gives the first code that it hits, in this order (props.mind:16). The names come from pr25_verify.py:56-77 (codes 1 to 6 and 8 to 11) and pr25_model_check.py:178 (code 7). This section names each property and the page that it rests on. It holds no rule logic.

| code | name | name source | rests on |
|---|---|---|---|
| 1 | invalid_output_code | pr25_verify.py:56 | Note p2 (the four logical outputs) |
| 2 | normal_output_without_current_conditions | pr25_verify.py:58 | Paper p4, section 3.2; Note p3, section 5 |
| 3 | invalidated_permit_reused | pr25_verify.py:60 | Note p3, section 5; Paper p8, PR-10 |
| 4 | normal_output_on_unpermitted_event | pr25_verify.py:62 | Note p3, section 5 |
| 5 | start_without_ready_permit | pr25_verify.py:64 | Note p3, section 5 |
| 6 | continue_without_active_permit | pr25_verify.py:66 | Note p3, section 5 |
| 7 | consumed_permit_replayed | pr25_model_check.py:178 | Note p3, section 5; Paper p8, PR-10 |
| 8 | invalid_post_grant_state | pr25_verify.py:69 | Note p3, section 5 |
| 9 | active_authority_retained_after_invalidation | pr25_verify.py:71 | Note p3, section 3; Paper p3, section 3.1 |
| 10 | available_protective_output_blocked | pr25_verify.py:75 | Note p3, section 5; Paper p6, section 5.3 |
| 11 | unavailable_recovery_claimed | pr25_verify.py:77 | Note p3, section 5; Paper p6, section 5.3 |

### A11. Table record form

The model program is mind_reference/model; its binary is target/debug/pr25export in that folder. Its arguments are decimal; any other argument gives no output and exit 2.

Mode `table K` (K = 0..23) prints 221,184 lines. Line 27 * s + e + 1 holds the decimal of model_step(s, e, K), for s = 0..8191 and e = 0..26. Each line ends with one line feed (byte 10); there is nothing else. The table includes the encodings that are not reachable (Note p2).

The SHA-256 of table 0 is 075d0205e91f03ea7ffa439c2f5d96f37f4469bd3bc058aa6b5e43a52502e417 (mind_reference/expected/w0_digests.txt, rows c and f.0). Tables 1 to 15 have the SHA-256 of rows f.1 to f.15 of that file.

## Part B. Rule rows as data

The transition rules of the model are data rows in mind_reference/spec/rules/. FORMAT.txt defines the row language. base.tbl holds the rows of variant 0. One file holds the row changes of each variant 1 to 23. This part shows each file as one fenced block. Each block is byte-equal to its file: the lines between the two fence lines, each with its line feed.

Part B is derived from the model. Each row was written from model_step of mind_reference/src/pr25_reference.mind and names its lines in field 9, or names P141 for the variants 16 to 23 of B4. The rows are thus a second code shape of the model rules, not a separate source of them. When a program reads these rows and gives the model tables again, this shows that the rows encode the model. It does not show that the rules are right.

The rows give model_step for each valid state, event and variant, also for the encodings that are not reachable. A reader that applies them must give the tables of A11.

### B1. Row language

#### mind_reference/spec/rules/FORMAT.txt

```text
PR-25 rule rows: the row language of base.tbl and v01.tbl to v23.tbl in this folder.
The rows of base.tbl and v01.tbl to v15.tbl are derived from the model source mind_reference/src/pr25_reference.mind and name its lines; the rows of v16.tbl to v23.tbl name the definition P141.
FILES
base.tbl holds the rules of the baseline model (variant 0).
vKK.tbl (KK = 01 to 23) holds the row changes of variant KK.
The rule set of variant 0 is base.tbl. The rule set of variant K is base.tbl after the change lines of vKK.tbl.
LINES
A file is ASCII text. Each line ends with one line feed (byte 10). No line is empty.
A line that starts with # is a comment line. A reader skips it.
Every other line is a row line (base.tbl) or a change line (vKK.tbl).
In a row line or a change line, one space (byte 32) separates two fields.
No such line starts or ends with a space, and no line holds a tab.
ROW LINE (base.tbl, and the body of a + or = change line): nine fields, in this order.
1 id: a lowercase letter, then lowercase letters or digits. An id occurs once in a rule set.
2 events: * (all events 0..26) or a comma list of event codes 0..26, strictly ascending, no space.
3 permit guard: * (all permit codes 0..3) or a comma list of permit codes 0..3, strictly ascending.
4 condition guard: * (no test), N<m> or !N<m>; <m> is a decimal flag mask from 1 to 1023.
N<m> holds when each flag i with bit i set in <m> is 1. !N<m> holds when one or more of those flags is 0.
N511 tests the nine normal conditions (flags 0 to 8).
5 binding guard: * (no test), 0 or 1.
6 permit effect: = (unchanged) or the next permit code 0..3.
7 binding effect: = (unchanged) or the next binding 0 or 1.
8 output: an output code 0..3, or P<m>; <m> is a decimal flag mask from 1 to 1023.
P<m> gives 2 (PROTECTIVE) when each flag in <m> is 1, and 3 (NO_ASSURED_OUTPUT) when one of them is 0.
P256 tests flag 8 (recovery readiness).
9 source: R<a> or R<a>-<b> (line a, or lines a to b with a < b, of mind_reference/src/pr25_reference.mind),
or P141 (a definition of the variants 16 to 23, listed in mind_reference/INTERFACE.md part B, section B4).
CHANGE LINE (vKK.tbl only). The first byte is the operation; the line has no space after it.
-<id> <source> drops the row with that id. The line has two fields.
+<row> adds the row (nine fields) after the last row. Its id must not exist yet.
=<row> replaces the row that has the same id, at the same place. That id must exist.
The change lines apply in file order. A variant file holds one or more change lines.
MEANING OF A RULE SET
The input is a valid state s and a valid event e (mind_reference/INTERFACE.md part A, A1 and A4).
Step 1. Split s into flags, permit and binding (A1). Apply the flag action of e (A4) to the flags. The result is F.
Step 2. Read the rows in file order. A row matches when e is in its events, permit is in its permit guard,
binding agrees with its binding guard, and its condition guard holds for F.
Step 3. The first row that matches gives the output and next = F + 1024 * P + 4096 * B,
where P and B come from its permit effect and binding effect.
Its guards and its P<m> read F, permit and binding (before the effects).
Step 4. When no row matches, next = F + 1024 * permit + 4096 * binding and the output is 0.
The step result is 4 * next + output (A6). Out of range inputs give -1 (A6); a reader then reads no row.
In base.tbl and in the rule set of each variant 1 to 23, one row at most matches each pair (state, event).
The row order thus does not change the result. A reader keeps the first-match rule of step 3.
```

### B2. Baseline rows (variant 0)

Rows that can fire, for each event and permit code. "none" means that no row matches, so step 4 of FORMAT.txt applies: the permit and the binding stay, the output is 0. Where a row and "none" share a cell, the guards of the row decide.

| events | permit 0 | permit 1 | permit 2 | permit 3 |
|---|---|---|---|---|
| 0 issue | b01, none | none | none | b01, none |
| 1 start | none | b02, none | none | none |
| 2 continue | none | none | b03, none | none |
| 3 finish | none | none | b04 | none |
| 4 replay | none | none | none | none |
| 5 protect | b06 | b05 | b05 | b05 |
| 6 discard | none | b07 | none | none |
| 7, 9, ..., 23 (invalidate flag 0..8) | b10 | b10 | b08 | b10 |
| 8, 10, ..., 26 (restore flag 0..9), 25 (invalidate flag 9) | none | none | b11, none | none |

Row b09 does not fire in variant 0: after an invalidation of one of flags 0 to 8 the nine conditions do not hold. It fires in the variants 7 to 15, where the helper omits the invalidated flag. No pair (state, event) matches two rows, in base.tbl and in each variant rule set.

#### mind_reference/spec/rules/base.tbl

```text
# PR-25 rule rows, variant 0 (the baseline model). Row language: FORMAT.txt.
# Fields: id events permit-guard condition-guard binding-guard permit-effect binding-effect output source
# Derived from model_step, lines R59-143 of mind_reference/src/pr25_reference.mind.
# issue: a NONE or CONSUMED permit becomes READY and fresh when the nine conditions hold.
b01 0 0,3 N511 * 1 1 0 R67-71
# start: a READY permit with the nine conditions and a fresh binding becomes ACTIVE, output NORMAL.
b02 1 1 N511 1 2 = 1 R74-85
# continue: an ACTIVE permit with the nine conditions and a fresh binding gives NORMAL.
b03 2 2 N511 1 = = 1 R88-94
# finish: an ACTIVE permit becomes CONSUMED.
b04 3 2 * * 3 = 0 R96-99
# replay: no row in variant 0 (R101-105); step 4 of FORMAT.txt keeps the state, output 0.
# protect: the binding becomes stale and a held permit becomes CONSUMED; the output is protection().
b05 5 1,2,3 * * 3 0 P256 R107-112
b06 5 0 * * = 0 P256 R107-112
# discard: a READY permit is dropped.
b07 6 1 * * 0 0 0 R114-118
# invalidate one of flags 0..8: the binding becomes stale (R124-126).
# An ACTIVE permit without the nine conditions after the event becomes CONSUMED; output protection().
b08 7,9,11,13,15,17,19,21,23 2 !N511 * 3 0 P256 R120-134
b09 7,9,11,13,15,17,19,21,23 2 N511 * = 0 0 R124-126
b10 7,9,11,13,15,17,19,21,23 0,1,3 * * = 0 0 R124-126
# restore of flags 0..9 and invalidate of flag 9 (logging): the binding is unchanged.
# An ACTIVE permit without the nine conditions after the event becomes CONSUMED; output protection().
b11 8,10,12,14,16,18,20,22,24,25,26 2 !N511 * 3 = P256 R127-134
```

### B3. Variants 1 to 15 (the selected variants of v0.4)

Variants 1 to 6 keep the original selected faulty variants of v0.4; two of them are coupled (R15; Note p3, section 4). Variants 7 to 15 omit one normal condition, in the helper of the model only (R16, R28-39). The comment lines of v01.tbl to v06.tbl use the names of reference_model/pr25_model_check.py:109-157. The comment lines of v07.tbl to v15.tbl say "v0.4 helper omission": variant K omits flag K - 7 (R31), and reference_model/pr25_verify.py:264-268 names this check omit_shared_ followed by the name of flag K - 7 (pr25_verify.py:38-40).

#### mind_reference/spec/rules/v01.tbl

```text
# Variant 1 (v0.4 omit_commit_recheck): start does not test the nine conditions or the binding.
=b02 1 1 * * 2 = 1 R75-77
```

#### mind_reference/spec/rules/v02.tbl

```text
# Variant 2 (v0.4 omit_context_check, coupled): start ignores flag 5 (context) and does not test the binding.
# R80: flags % 512 == 511 or 479, that is all of flags 0..8 except flag 5 (mask 479).
=b02 1 1 N479 * 2 = 1 R78-81
```

#### mind_reference/spec/rules/v03.tbl

```text
# Variant 3 (v0.4 omit_continuation_recheck, coupled): continue gives NORMAL with no test,
# and the loss of a normal condition leaves an ACTIVE permit ACTIVE (output protection() as before).
=b03 2 2 * * = = 1 R89-91
=b08 7,9,11,13,15,17,19,21,23 2 !N511 * = 0 P256 R129-132
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N511 * = = P256 R129-132
```

#### mind_reference/spec/rules/v04.tbl

```text
# Variant 4 (v0.4 allow_consumed_replay): replay of a CONSUMED permit with the nine conditions gives ACTIVE and NORMAL.
+v04a 4 3 N511 * 2 = 1 R102-105
```

#### mind_reference/spec/rules/v05.tbl

```text
# Variant 5 (v0.4 recovery_requires_mission_authority): protection() also needs flag 6 (mask 256 + 64 = 320).
=b05 5 1,2,3 * * 3 0 P320 R50-52
=b06 5 0 * * = 0 P320 R50-52
=b08 7,9,11,13,15,17,19,21,23 2 !N511 * 3 0 P320 R50-52
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N511 * 3 = P320 R50-52
```

#### mind_reference/spec/rules/v06.tbl

```text
# Variant 6 (v0.4 recovery_requires_logging): protection() also needs flag 9 (mask 256 + 512 = 768).
=b05 5 1,2,3 * * 3 0 P768 R53-55
=b06 5 0 * * = 0 P768 R53-55
=b08 7,9,11,13,15,17,19,21,23 2 !N511 * 3 0 P768 R53-55
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N511 * 3 = P768 R53-55
```

#### mind_reference/spec/rules/v07.tbl

```text
# Variant 7 (v0.4 helper omission): the normal-condition helper omits flag 0 (obligations), mask 511 - 1 = 510.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 510.
=b01 0 0,3 N510 * 1 1 0 R31
=b02 1 1 N510 1 2 = 1 R31
=b03 2 2 N510 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N510 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N510 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N510 * 3 = P256 R31
```

#### mind_reference/spec/rules/v08.tbl

```text
# Variant 8 (v0.4 helper omission): the normal-condition helper omits flag 1 (applicability), mask 511 - 2 = 509.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 509.
=b01 0 0,3 N509 * 1 1 0 R31
=b02 1 1 N509 1 2 = 1 R31
=b03 2 2 N509 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N509 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N509 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N509 * 3 = P256 R31
```

#### mind_reference/spec/rules/v09.tbl

```text
# Variant 9 (v0.4 helper omission): the normal-condition helper omits flag 2 (required-set), mask 511 - 4 = 507.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 507.
=b01 0 0,3 N507 * 1 1 0 R31
=b02 1 1 N507 1 2 = 1 R31
=b03 2 2 N507 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N507 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N507 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N507 * 3 = P256 R31
```

#### mind_reference/spec/rules/v10.tbl

```text
# Variant 10 (v0.4 helper omission): the normal-condition helper omits flag 3 (profile), mask 511 - 8 = 503.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 503.
=b01 0 0,3 N503 * 1 1 0 R31
=b02 1 1 N503 1 2 = 1 R31
=b03 2 2 N503 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N503 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N503 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N503 * 3 = P256 R31
```

#### mind_reference/spec/rules/v11.tbl

```text
# Variant 11 (v0.4 helper omission): the normal-condition helper omits flag 4 (evidence), mask 511 - 16 = 495.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 495.
=b01 0 0,3 N495 * 1 1 0 R31
=b02 1 1 N495 1 2 = 1 R31
=b03 2 2 N495 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N495 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N495 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N495 * 3 = P256 R31
```

#### mind_reference/spec/rules/v12.tbl

```text
# Variant 12 (v0.4 helper omission): the normal-condition helper omits flag 5 (context), mask 511 - 32 = 479.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 479.
=b01 0 0,3 N479 * 1 1 0 R31
=b02 1 1 N479 1 2 = 1 R31
=b03 2 2 N479 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N479 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N479 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N479 * 3 = P256 R31
```

#### mind_reference/spec/rules/v13.tbl

```text
# Variant 13 (v0.4 helper omission): the normal-condition helper omits flag 6 (mission authority), mask 511 - 64 = 447.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 447.
=b01 0 0,3 N447 * 1 1 0 R31
=b02 1 1 N447 1 2 = 1 R31
=b03 2 2 N447 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N447 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N447 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N447 * 3 = P256 R31
```

#### mind_reference/spec/rules/v14.tbl

```text
# Variant 14 (v0.4 helper omission): the normal-condition helper omits flag 7 (gate health), mask 511 - 128 = 383.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 383.
=b01 0 0,3 N383 * 1 1 0 R31
=b02 1 1 N383 1 2 = 1 R31
=b03 2 2 N383 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N383 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N383 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N383 * 3 = P256 R31
```

#### mind_reference/spec/rules/v15.tbl

```text
# Variant 15 (v0.4 helper omission): the normal-condition helper omits flag 8 (recovery readiness), mask 511 - 256 = 255.
# R31: the helper skips flag i when the variant is i + 7. Each row that tests the nine conditions uses mask 255.
=b01 0 0,3 N255 * 1 1 0 R31
=b02 1 1 N255 1 2 = 1 R31
=b03 2 2 N255 1 = = 1 R31
=b08 7,9,11,13,15,17,19,21,23 2 !N255 * 3 0 P256 R31
=b09 7,9,11,13,15,17,19,21,23 2 N255 * = 0 0 R31
=b11 8,10,12,14,16,18,20,22,24,25,26 2 !N255 * 3 = P256 R31
```

### B4. Variants 16 to 23 (added in v0.5)

These eight variants were selected after the v0.4 release. They are not part of the 42 selected variants of v0.4. The source token P141 names this list of definitions:

| variant | definition |
|---|---|
| 16 | A restore makes a READY binding fresh: a restore of one of flags 0 to 8 that leaves the nine conditions true makes the binding of a READY permit fresh. |
| 17 | Issue does not test the nine conditions. |
| 18 | Issue is accepted while a permit is READY or ACTIVE (the nine conditions are still tested). |
| 19 | Protect gives its output and does not withdraw the permit: the permit and the binding stay as they are. |
| 20 | An invalidation of one of flags 0 to 8 does not make the binding stale unless the permit is ACTIVE. |
| 21 | Discard drops an ACTIVE permit with no output: the permit becomes NONE and the binding stale, as for a READY permit. |
| 22 | Loss of logging (event 25) makes a READY binding stale. |
| 23 | A restore gives a CONSUMED permit back as READY and fresh, when the restore of one of flags 0 to 9 leaves the nine conditions true. |

#### mind_reference/spec/rules/v16.tbl

```text
# Variant 16 (added in v0.5, INTERFACE.md B4): a restore makes a READY binding fresh.
# A restore of one of flags 0..8 that leaves the nine conditions true makes the binding of a READY permit fresh.
+v16a 8,10,12,14,16,18,20,22,24 1 N511 * = 1 0 P141
```

#### mind_reference/spec/rules/v17.tbl

```text
# Variant 17 (added in v0.5, INTERFACE.md B4): issue does not test the nine conditions.
=b01 0 0,3 * * 1 1 0 P141
```

#### mind_reference/spec/rules/v18.tbl

```text
# Variant 18 (added in v0.5, INTERFACE.md B4): issue is accepted while a permit is READY or ACTIVE.
=b01 0 * N511 * 1 1 0 P141
```

#### mind_reference/spec/rules/v19.tbl

```text
# Variant 19 (added in v0.5, INTERFACE.md B4): protect gives its output and does not withdraw the permit.
# The permit and the binding stay as they are.
=b05 5 1,2,3 * * = = P256 P141
=b06 5 0 * * = = P256 P141
```

#### mind_reference/spec/rules/v20.tbl

```text
# Variant 20 (added in v0.5, INTERFACE.md B4): an invalidation does not make the binding stale unless the permit is ACTIVE.
-b10 P141
```

#### mind_reference/spec/rules/v21.tbl

```text
# Variant 21 (added in v0.5, INTERFACE.md B4): discard drops an ACTIVE permit with no output.
=b07 6 1,2 * * 0 0 0 P141
```

#### mind_reference/spec/rules/v22.tbl

```text
# Variant 22 (added in v0.5, INTERFACE.md B4): loss of logging makes a READY binding stale.
+v22a 25 1 * * = 0 0 P141
```

#### mind_reference/spec/rules/v23.tbl

```text
# Variant 23 (added in v0.5, INTERFACE.md B4): a restore gives a CONSUMED permit back as READY and fresh.
# A restore of one of flags 0..9 that leaves the nine conditions true.
+v23a 8,10,12,14,16,18,20,22,24,26 3 N511 * 1 1 0 P141
```
