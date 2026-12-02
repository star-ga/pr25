# PR-25 Verification Note v0.5

Scope. This Note reports logical reference-model results only. It does not report simulation, hardware validation, certification, or a physical robot safety proof. The 25 families are candidate requirement families; the number 25 is not claimed to be complete or minimal. The Note adds no rule text. Where it names a gap in the v0.4 rule text, it states the gap as an open point.

Cite form. "Paper pN" is page N of PR25_Public_Technical_Paper_v0.4.pdf. "Note v0.4 pN" is page N of PR25_Verification_Note_v0.4.pdf. "Model LN" is line N of mind_reference/src/pr25_reference.mind. Page numbers are the printed page footers. Every count of this Note that a gate measures carries a marker in the Markdown source; the gate G15 compares each marked number with the value of its key in results/results.txt.

## 1. What ran

The project sources are MIND. They are compiled by the public mindc 0.10.4 release, a Rust-hosted compiler. This is not a self-hosted toolchain.

- Compiler: mindc 0.10.4 (version line `mind 0.10.4`). Its binary SHA-256 is:

  ```
  eb0b96d6f0f52c65199df22824e31a93b27119bff60dc239f530a36c28bc0502
  ```

  Gate G0 stops the run when the SHA-256 of the file differs from the digest in mind_reference/expected/compiler.txt.
- Backend: every program is built with `mindc build --backend native`, the native backend. The gates start two kinds of program only: the mindc file and the ELF files that this build writes. Each program runs with an empty environment.
- Projects (mind_reference/gate/PROJECTS.txt): model, model/pack, gate, boundary, boundary_oracle, spec, judge, v04port.
- The ELF SHA-256 of each project, from two clean builds that gave the same bytes (G4, results key `g04.<project>.elf_sha256`):

| Project | ELF SHA-256 |
|-----------------|------------------------------------------------------------------|
| model | `6a70d9cbedbb455b635b8ba7e36cd68121b3d6927c070c496dfcb8c68a38ee1b` |
| model/pack | `3fef2d54392dfc5876c270a3f179ef1b3573f1b8850321616823dbb3c4b689f4` |
| gate | `7a0e5395ddbb949eac4cfd5a4ff1ae378de21667fced1653875e8eccb76dc133` |
| boundary | `f14807885c1bc466a3a7abe73094ea8037d508af01bd9b3e5781a65482b4a172` |
| boundary_oracle | `f4ccac430356abf5045376b664ca92a66903de33cbe978477f5025ea39b91481` |
| spec | `28b624dcb45ab4c2849f3a8656d879b3bbac0925e42a91704483d9d5092e2d9e` |
| judge | `cf80907decda2a90a9114e8616fd3a7002a502901ae54548bfb2831f8428634c` |
| v04port | `419124b9e7dd9b655516c9acf7a2ed385f47511c12098dbd73ed639ffcb6a56b` |

- The file SHA256SUMS.txt lists every tracked file of the package except itself. These digests are integrity checks, not signatures.
- The v0.4 Python files stay in reference_model/ byte for byte. This Note does not re-run them. The v0.4 numbers in section 3 are those of the Note v0.4.
- Reproduction: build the gate (`mindc check` and `mindc build --backend native` in mind_reference/gate), then run `target/debug/pr25gate <path of mindc>` from that folder. The run prints one `PASS G<n>` or `FAIL G<n>` line per gate and a TOTALS line, and exits 0 only when every gate passed.

## 2. The gates

Each gate prints its own PASS and FAIL lines. A gate that checks something carries a red control: a committed wrong input that the gate must turn red. The selftest of the gate program runs these controls.

| Gate | What it checks |
|---|---------------------|
| G1 | for each project: `mindc check`, `mindc build --backend native`, the ELF exists |
| G2 | the model ELF in mode `selfcheck` prints exactly mind_reference/EXPECTED_OUTPUT.txt |
| G3 | repeated runs of that mode give one output hash and one exit status |
| G4 | for each project: two clean builds give the same ELF bytes |
| G5 | model table 0 and spec table 0: the same <!--r:g05.table00.records-->221,184 records; the rule rows of the spec equal the rows of mind_reference/INTERFACE.md |
| G6 | model and spec tables of the variants 1 to 23 are the same; the count of compared tables equals the count of variant files |
| G7 | the judge on model table 0: breadth-first census, closed form, grant safety, progress; Part B product search; red and green fixtures |
| G8 | the judge on the 15 graph variants (Part A, with a property name and a trace); the 27 fold variants; G8b, the variants 16 to 23 |
| G9 | the model with the omitted required-set helper passes its own old check; the judge rejects its table |
| G10 | model words, positional cases and end-to-end admission against the spec, as printed text; the fold variants by their printed text |
| G11 | the boundary programs and the oracle on descriptor records, list cases and the model range refusal |
| G12 | no shared function body, file or symlink across model, spec, judge, boundary and boundary_oracle |
| G13 | the source chain from the file as received to the v0.4 reference, the port snapshot and v04port |
| G14 | per-source-file evidence: a second emit equals the committed `.mic3` file; `mindc verify` gives the result of its class |
| G15 | the results and the public text: markers, banned words, required sentences, the results artifact |
| G16 | the page data: five binary tables, the records of the article, the <!--r:g16.states.checked-->3,078 states |

The file results/results.txt holds the keys of one run in which G1 to G14 and G16 passed. The file results/GATE_RUN.txt records one full run.

G6 is bounded as a second code shape. The spec program follows a table derived from the model. G6 shows that the spec program reproduces that derived table for all 23 variants. It does not check the model against the Paper.

## 3. Counts and correspondence with the Note v0.4

Each row pairs a number of the Note v0.4 (Python) with the number of this build (MIND) and the gate that measures it. The MIND number is the value of the key in results/results.txt.

| Note v0.4 (Python) | MIND number | Key | Gate |
|---|---|---|---|
| 3,078 reachable states | <!--r:g07.states-->3,078 | g07.states | G7 |
| 83,106 transitions | <!--r:g07.transitions-->83,106 | g07.transitions | G7 |
| witness of 12 events at most | <!--r:g07.witness-->12 | g07.witness | G7 |
| 221,184 transition comparisons | <!--r:g05.table00.records-->221,184 | g05.table00.records | G5 |
| 6 accumulator states | <!--r:g10.fold_states-->6 | g10.fold_states | G10 |
| 72 accumulator transitions | <!--r:g10.fold_transitions-->72 | g10.fold_transitions | G10 |
| 271,453 bounded sequences | <!--r:g10.words-->271,453 | g10.words | G10 |
| 302 positional executions | <!--r:g10.positional-->302 | g10.positional | G10 |
| 42 of 42 selected variants | <!--r:g08.detected_total-->42 | g08.detected_total | G8 |
| 3,088 states with the omitted helper | <!--r:g09.coupled_states-->3,088 | g09.coupled_states | G9 |
| 83,376 transitions with the omitted helper | <!--r:g09.coupled_transitions-->83,376 | g09.coupled_transitions | G9 |

Further counts of this build:

- G7 census of the <!--r:g07.states-->3,078 states by permit value: NONE <!--r:g07.census.none-->1,024, READY <!--r:g07.census.ready-->1,026, ACTIVE <!--r:g07.census.active-->2, CONSUMED <!--r:g07.census.consumed-->1,026. The product search of the model with the observer of Part B reaches <!--r:g07.product_states-->3,080 states and <!--r:g07.product_transitions-->83,160 transitions with <!--r:g07.observer_hits-->0 observer hits on the model. The judge holds <!--r:g07.fixtures-->42 red and green fixtures and <!--r:g07.observer_fixtures-->7 planted observer tables.
- G3: <!--r:g03.runs-->10 runs gave <!--r:g03.distinct-->1 distinct result.
- G6: <!--r:g06.tables-->23 model tables equal the spec tables, and <!--r:g06.variant_files-->23 variant files exist.
- G10: the model prints <!--r:g10.words-->271,453 words; the spec admits <!--r:g10.spec_admitted-->2,541 of them and the model admits <!--r:g10.e2e_admitted-->2,541, with <!--r:g10.e2e_mismatch-->0 mismatches. The second fold column is `-` on all <!--r:g10.r2_absent-->271,453 lines: the model has one fold. The positional comparison has <!--r:g10.positional_mismatch-->0 mismatches.
- G11: <!--r:g11.part1.records-->7,000 descriptor records, <!--r:g11.boundary.corpus.cases-->60 corpus cases for the classifier, <!--r:g11.boundary_oracle.cases.cases-->51 hand cases for the oracle, and <!--r:g11.range.calls_refused-->104 refused range calls of the model.
- G12: <!--r:g12.shared-->0 shared function bodies over <!--r:g12.file_pairs-->509 file pairs.
- G14: evidence files for <!--r:g14.files-->73 source files.
- G16: the page data holds <!--r:g16.states.checked-->3,078 states, <!--r:g16.records.compared-->485 compared records and <!--r:g16.pack.files-->5 binary tables.

The Note v0.4 reported 19 rejected malformed examples. G11 checks other inputs (descriptor records and list cases of the boundary programs). This Note makes no case-for-case claim between the two sets. The counts of different tests are not summed into a score.

## 4. Results per variant

The 42 selected variants of the Note v0.4 are 27 fold variants (25 omitted slots, one stale-as-pass variant, one vacuous empty set), 6 supervisor variants and 9 shared-helper variants. The 15 graph variants are the 6 supervisor and the 9 shared-helper variants.

### 4.1 Graph variants 1 to 15

For each graph variant, the judge finds a Part A property with a trace on the variant's own graph, and each result equals the v0.4 record in status, property and trace length: <!--r:g08.graph_found-->15 of 15 found, <!--r:g08.graph_record_equal-->15 of 15 equal. The column D is the count of records of the variant table that differ from table 0 over all 8,192 encodings and 27 events (key `g08.diff.vNN`). No variant has a count of 0.

| Variant | Name | First Part A property | D |
|---------|-----------------------------------|------------------------------------------|----------|
| 1 | omit_commit_recheck | normal_output_without_current_conditions | <!--r:g08.diff.v01-->2,046 |
| 2 | omit_context_check | normal_output_without_current_conditions | <!--r:g08.diff.v02-->6 |
| 3 | omit_continuation_recheck | active_authority_retained_after_invalidation | <!--r:g08.diff.v03-->42,926 |
| 4 | allow_consumed_replay | invalidated_permit_reused | <!--r:g08.diff.v04-->4 |
| 5 | recovery_requires_mission_authority | available_protective_output_blocked | <!--r:g08.diff.v05-->12,288 |
| 6 | recovery_requires_logging | available_protective_output_blocked | <!--r:g08.diff.v06-->12,248 |
| 7 | omit_shared_flag_0 | active_authority_retained_after_invalidation | <!--r:g08.diff.v07-->92 |
| 8 | omit_shared_flag_1 | active_authority_retained_after_invalidation | <!--r:g08.diff.v08-->92 |
| 9 | omit_shared_flag_2 | active_authority_retained_after_invalidation | <!--r:g08.diff.v09-->92 |
| 10 | omit_shared_flag_3 | active_authority_retained_after_invalidation | <!--r:g08.diff.v10-->92 |
| 11 | omit_shared_flag_4 | active_authority_retained_after_invalidation | <!--r:g08.diff.v11-->92 |
| 12 | omit_shared_flag_5 | active_authority_retained_after_invalidation | <!--r:g08.diff.v12-->92 |
| 13 | omit_shared_flag_6 | active_authority_retained_after_invalidation | <!--r:g08.diff.v13-->92 |
| 14 | omit_shared_flag_7 | active_authority_retained_after_invalidation | <!--r:g08.diff.v14-->92 |
| 15 | omit_shared_flag_8 | active_authority_retained_after_invalidation | <!--r:g08.diff.v15-->92 |

### 4.2 Fold variants

G8 and G10 compare the printed text of each of the 27 fold variants with the spec. A variant is detected when its printed words differ from the spec words, or its printed positional cases differ from the spec positional cases. The model has one fold, so the second fold column of G10 is `-` on every line. Result: <!--r:g08.fold_variants_detected-->27 of 27 fold variants are detected. <!--r:g08.fold_by_word-->7 differ on a word (the slot variants 1 to 5, the stale-as-pass variant and the vacuous empty set). <!--r:g08.fold_by_positional-->20 differ on no word and are found only on a positional case (the slot variants 6 to 25).

The total of detected selected variants is <!--r:g08.detected_total-->42: <!--r:g08.fold_variants_detected-->27 fold variants and the other detected variants are graph variants.

### 4.3 Variants 16 to 23 (added in v0.5)

These variants are reported apart from the 42 and are never summed with them (section 9). G8b judges each of them with both parts of the judge and with the table difference.

| Variant | Definition (short) | Part A | Observer | D |
|---|--------------|---|---|----|
| 16 | a restore makes a READY binding fresh | not found | found | <!--r:g08.diff.v16-->36 |
| 17 | issue does not test the nine conditions | not found | found | <!--r:g08.diff.v17-->4,088 |
| 18 | issue is accepted while a permit is READY or ACTIVE | not found | found | <!--r:g08.diff.v18-->6 |
| 19 | protect gives its output and keeps the permit | not found | found | <!--r:g08.diff.v19-->6,144 |
| 20 | an invalidation makes the binding stale only for an ACTIVE permit | not found | found | <!--r:g08.diff.v20-->27,648 |
| 21 | discard drops an ACTIVE permit with no output | not found | found | <!--r:g08.diff.v21-->2,048 |
| 22 | loss of logging makes a READY binding stale | not found | not found | <!--r:g08.diff.v22-->1,024 |
| 23 | a restore gives a CONSUMED permit back as READY | not found | found | <!--r:g08.diff.v23-->76 |

Part A finds <!--r:g08.g8b_part_a-->0 of the 8 variants. The observer of Part B finds <!--r:g08.g8b_observer-->7 of the 8. The table difference against table 0 shows <!--r:g08.g8b_table_difference-->8 of the 8, and <!--r:g08.g8b_table_difference_only-->1 variant (variant 22) is shown only by that difference. With the rows of the observer rule class H1 removed (a rule-row mutant), variant 16 passes both parts (key `g08.minus_a_rows_held`). Variant 22 passes both parts of the judge: this is a measured result, not a claim that the variant is harmless.

## 5. The separately written programs and their limits

The programs that give the results are separately written MIND programs. Each statement below gives a limit.

- model: the exporter and rule of the finite model. It is the program under test.
- spec: a second code shape. It follows a table of rules that is derived from the model. spec/ is not third-party work.
- judge Part A: the 10 v0.4 properties by name (11 codes). Part A shares the state encoding with the model.
- judge Part B: a history observer with rule rows written from the Paper (section 2.2, 3.1, 4.2, 4.4 and the rules PR-03 and PR-10). It reads the event, the output and the nine condition bits. It does not read the permit or the binding. judge/ is not third-party work.
- Who wrote the Part B rows. A second model, of another model family than the other programs, wrote the rows from the three PDFs and from part A of the interface document, in a tree with no model source and no rows derived from the model. A review by the first model family, which had the model in view, then found two wrong rows (end_discard and start_live). The second model corrected them in a second step. It got the two points as questions about the paper text, with event and output sequences that came from the review's own simulation, and its corrected rows equal the rows that the review proposed. So these two rows are not blind work. The other rows are.
- boundary and boundary_oracle. The oracle is stated apart from the model's helper. It shares the state encoding and the author.
- Common to all programs: same operator, same machine, not third-party. No program is a review by a third party.

Two findings from the construction.

- In the first version, three short helper functions of the oracle had the same body as three functions of the classifier; the lint found them, and they were written again in another form.
- The digit test (bytes 48 to 57) is written in both the judge and the oracle, as a step of each program.

The gate G12 checks that no function body, file or symlink is shared across the five projects, after the token normalisation of the lint. The lint finds a renamed copy. It cannot find a different program with the same meaning.

## 6. Evidence files and the records artifact

Evidence files. For each of the <!--r:g14.files-->73 source files of the list mind_reference/gate/EVIDENCE_FILES.txt, `mindc <file> --emit-evidence <file>.mic3` writes a per-source-file, hash-anchored record of the compiled IR body. It is not signed. Its provenance fields (schema, substrate, toolchain) are not authenticated. It does not bind the native ELF or the composed program. No evidence attribute is used, because the verifier does not protect an attribute value. G14 emits each file again, compares the bytes with the committed file, and runs `mindc verify` with the result that the class of the file gives.

Records artifact. The page data and the results are also written as MAP records of a mic@3 artifact. The trace hash covers the IR body only. The MAP records of an unsigned artifact are pinned by the SHA-256 of the file. The artifact is not signed. The file results/results.txt holds the same values as plain `key value` lines in byte order.

## 7. Correspondence of the model bits to the Paper conjuncts

The Paper gives one admission predicate, NormalEligible, with seven conjuncts (Paper p4). The model keeps ten Boolean flags, bits 0 to 9, named in Model L8-L9; nine of them form the normal set that the helper `implementation_normal` tests (Model L28-L39) and flag 9 is logging (Model L9). The v0.4 text has no table that pairs the flags with the conjuncts, so the pairing below is a reading of the flag names against the quoted conjunct text.

| Bit | Model flag (Model L8-L9) | Conjunct of NormalEligible (Paper p4) |
|---|---------|---------------------|
| 0 | obligations | "for every r in R(P,m,a,t): verdict(r,t) = PASS" |
| 1 | applicability | "ApplicabilityResolved(P,m,a,t)" |
| 2 | required-set | "R(P,m,a,t) is nonempty" |
| 3 | profile | "ProfileApprovedAndValid(P)" |
| 4 | evidence | "ContextAndEvidenceValid(a,t)" |
| 5 | context | "ContextAndEvidenceValid(a,t)" |
| 6 | mission authority | no conjunct in the v0.4 text |
| 7 | gate health | "EnforcementHealthy(t)" |
| 8 | recovery readiness | "ProtectiveResponseReady(a,t)" |
| 9 | logging | not a conjunct of NormalEligible |

- Bits 4 and 5 share one conjunct. The Paper writes evidence and context as one conjunct (Paper p4); the model keeps two bits (Model L8-L9).
- Bit 6 sits in the normal set (Model L8-L9, L28-L39) and has no conjunct in the v0.4 text (Paper p4). The only sentence of the Paper that names mission permission expiry says that it must not block protection where the profile claims tolerance of that failure (Paper p6).
- Bit 9 is outside the normal set (Model L9, L28-L39). The Paper says that unavailable routine logging must not block protection where the profile claims tolerance of that failure (Paper p6) and that a full log device must not block urgent protection (Paper p10, PR-22).
- NO_ASSURED_OUTPUT: no sentence in the v0.4 rule text (Paper p3-p4) names this output. The Note v0.4 names it as an output of the model (Note v0.4 p2, p3) and the model returns it on a protective transition when bit 8 is clear (Model L14, L46-L48, L112, L128-L133). The nearest Paper sentence is a family boundary note: "When recovery premises are lost, report the loss of the assurance claim" (Paper p10, PR-19).
- Bit 0 pairs with the last conjunct only by reading: the Paper defines R as the hard obligations due at the decision point (Paper p3, section 3.2), and the model holds all of them as one bit (Model L8).

## 8. Open points of the rule text

Each point is a statement about the v0.4 text. None of them adds a rule.

1. Contract, permit and grant have no definition. The rule text uses "contract" (Paper p3, section 3.1) and "grants" (Paper p3, section 3.1; Paper p4, NORMAL_GRANT). The Paper defines "Profile" and "Approval" (Paper p2, p3, section 2.1) and does not define these three words. It says that the representation of the authority decision is implementation-defined and that it prescribes no permit format (Paper p4, section 4.1). The only formal line about a grant is one implication, NORMAL_GRANT(a,t) implies NormalEligible(a,t) (Paper p4, section 3.2).
2. No lifecycle rule. The Paper gives four phases (Paper p3, section 2.2) and one admission predicate (Paper p4, section 3.2). It states a condition for a grant (Paper p4, section 3.2) and requires that a change invalidates dependent normal authority (Paper p5, section 4.3), but it gives no rule that orders issue, start, use and end of one decision. The model has the events issue, start, continue, finish, replay, protect and discard (Model L11) and four permit values (Model L10).
3. No predicate for the protective contract. The Paper says that protection is admitted separately and is not an unrestricted exception (Paper p4, section 3.3). It says that a protective contract declares its own prerequisites (Paper p6, section 5.3) and that protective authority permits only separately justified behavior (Paper p3, section 2.1). It gives no predicate for protective eligibility that matches NormalEligible.
4. The rule text gives no output for a protective response that is not ready. NormalEligible requires ProtectiveResponseReady (Paper p4), so lost readiness ends normal admission, and the rule then requires the profile-defined protective response (Paper p3, section 3.1). The Paper says what to report when recovery premises are lost only in a family boundary note (Paper p10, PR-19). The model returns NO_ASSURED_OUTPUT in this case on a protective transition (Model L46-L48, L112, L128-L133).
5. The origin of the deadline is not stated. The rule text requires a protective response "within its justified deadline" (Paper p3, section 3.1). The Paper assigns deadlines to application profiles (Paper p1, Abstract) and lists a start deadline, a control horizon and a completion deadline (Paper p5, section 4.3). It gives no rule that derives a deadline value. The model has no clock (Model L7-L10; Note v0.4 p3, section 5).

## 9. Mutation report

This section follows Paper p14, section 9.2: the selection process, equivalent or invalid variants, exclusions, concrete counterexamples, and remaining blind spots. Detection of selected faults is not a universal failure-coverage percentage.

Selection. The Note v0.4 reports 42 variants as selected: 27 verdict variants, 6 original supervisor variants and 9 shared-helper variants. The 8 variants 16 to 23 were selected after the v0.4 release and are not part of the 42. They are reported with the measured result of each checker (section 4.3), and they are never summed with the 42.

Symmetry of the selection. The table shows how the 42 divide into groups of one fault at several places.

| Group | Variants | Result of the data |
|---|---------|----------------|
| rule variants 1 to 5 of the fold | omit_pr_01 to omit_pr_05 | each differs from the spec on many words |
| rule variants 6 to 25 of the fold | omit_pr_06 to omit_pr_25 | no word differs; positional cases differ for each |
| shared-helper variants | omit one of 9 conditions | each differs from table 0 on the same count of records (<!--r:g08.diff.v07-->92) |
| supervisor variants | 6 original | 2 of the 6 are coupled: the checker shares the helper that the variant changes |
| stale-as-pass, vacuous empty set | 2 | differ on many words |

The 25 omitted-rule variants are one fault at 25 positions of a fold that has no position input; the words of length 0 to 5 reach 5 of the positions. The 9 shared-helper variants are one fault at 9 conditions. So the 42 are not 42 separate faults, and the count 42 must not be read as a measure of coverage. The data shows this and no more: it does not show why the shared-helper variants all give the same count.

Equivalent or invalid variants. Each variant of 1 to 23 differs from table 0 on at least one record (section 4). No variant is therefore equivalent to the model on the tables. Variant 22 is found only as a table difference.

Exclusions. This Note has no record of a variant that was built and then left out. The variants that were not built are outside the report.

Concrete counterexamples. For each graph variant 1 to 15 the judge prints a Part A property and a trace on the variant's own graph (section 4.1). For each of the variants 16 to 21 and 23 the observer prints a rule class and a trace. Variant 19 hits three rule classes.

Blind spots.

- Over-restriction. The variants 5, 6 and 22 make the model more restrictive; the other variants weaken a check or keep authority. Part A names one over-restriction property: protective output that is blocked while it is available. Variant 22 is the one that neither part of the judge finds.
- Fold variants 6 to 25 differ on positional cases only. A word-level check cannot find them.
- Variant 22 passes both parts of the judge.
- The observer reads the event, the output and the nine bits. A fault that shows only in the permit or the binding can be seen only through the table difference.
- The variants are faults of the model rule. A fault in the rule text (section 8) is not a variant.

## 10. Model boundary

1. The model has no state for a protective action in progress: its state holds flags, one permit value and one binding bit (Model L7-L10), and the protect event sets a permit that is not NONE to CONSUMED, sets the binding to stale and sets the output in one step (Model L107-L112).
2. The event `continue` has no bound: it emits NORMAL while the permit is ACTIVE, the binding is fresh and the conditions hold, and it changes no state and counts nothing (Model L87-L95), so the model has no control horizon (compare Paper p5, section 4.3).
3. A new permit can be issued at once after protect or finish: the issue event accepts permit NONE or CONSUMED when the normal set holds (Model L67-L69), and finish of an ACTIVE permit leaves it CONSUMED, while protect leaves it CONSUMED or NONE (Model L96-L98, L107-L110), so no restart condition stands between them (compare Paper p5, section 5.3; Paper p11, section 7.2).

The claim boundary is unchanged from the Note v0.4: a finite logical model was checked. The inputs of the model are trusted. Sensor validity, physical dynamics, real scheduling, actuator lag and deployment validation are outside the model.

## 11. What agreement of two programs shows

The model has a second code shape: the MIND program is a second implementation of the same model, written by the same authors. This Note uses "second code shape" and "separately written" for programs that were written separately from each other.

What agreement shows. When two separately written programs give the same result on every input of the finite model, the following faults are each unlikely to be present in only one of them:

- a coding slip, such as one condition left out of a helper;
- an encoding slip, such as a wrong weight for one flag bit;
- a toolchain fault that changes the result of one program and not the other (a fault that both programs meet through one compiler is not covered);
- a nondeterministic run, whose result would differ between two runs.

The Paper gives the reverse case. A checker and a model that called the same helper: the old checker still returned PASS when that helper was weakened (Paper p15, "Verification defect found"; Note v0.4 p3, section 3). Separate programs remove that shared-helper link only when they call no common helper code.

What agreement does not show. Agreement does not show that a rule is right, or that a rule exists. The programs share the rule text, so a wrong or missing rule in that text is in both of them. The open points of section 8 and the mission authority row of section 7 are examples: both programs encode a normal condition (Model L8-L9) that is not a conjunct of NormalEligible (Paper p4).

What is shared. Both programs share the state encoding of flags, permit and binding (Model L7-L10), the authors, and the machine on which they run. The Paper keeps the checker, the oracle, the interpreter and the abstraction in the trust base (Paper p15, "Model boundary"). Agreement of the programs is therefore a check of the programs against each other. It is not a review by a third party, and it is not a proof about any robot.
