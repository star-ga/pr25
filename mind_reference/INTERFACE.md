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

The result is -1 when s is outside 0..8191, e is outside 0..26 or k is outside the variant range (R13, R60-61). In v0.4 the variant range is 0..15 (R60). The v0.5 model adds the variants 16 to 23 (Part B, B3), so its range is 0..23.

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
