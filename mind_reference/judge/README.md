# pr25judge: the judge of a model table (Part A and Part B)

A MIND program, built on the native backend of `mindc 0.10.4`, that reads a table of the
finite PR-25 reference model and checks it against property rows. Its results are
logical reference-model results only. They are not simulation, not hardware validation,
not certification and not a physical robot safety proof. The 25 families are candidate
requirement families; "25" is not claimed complete or minimal.

## What the judge shares with the model

- Part A shares the state encoding with the model: the encoding, the flags, the permit
  and binding codes, the events, the outputs, the step result form and the initial state
  of `../INTERFACE.md` part A.
- The property rows of `rules/part_a.tbl` are data rows. They were written from the text
  of `PR25_Public_Technical_Paper_v0.4.pdf` (Paper) and `PR25_Verification_Note_v0.4.pdf`
  (Note), and each row names its page. The codes and names are those of
  `../INTERFACE.md` part A, A10. The row language is `rules/FORMAT.txt`.
- The reachable set that the search is compared with is the closed form of
  `../INTERFACE.md` part A, A8 (`src/closed.mind`).
- Part B is a history observer. Its rows `rules/observer.tbl` were written from the
  text of the Paper (sections 2.2, 3.1, 4.2 and 4.4, PR-03 and PR-10) by an external
  seat of a second model family, with the three PDFs and part A of `../INTERFACE.md`
  only, in a tree with no model source and no rule rows derived from the model.
  `rules/OBSERVER_SOURCES.txt` names the sentence of each row. A review by the first
  model family, which had the model in view, found two wrong rows. The seat corrected
  them in a second step, from questions about the paper text with event and output
  sequences of the review: the rows `end_discard` and `start_live` are therefore not
  blind work; the other rows are. Part B reads the event, the output and the nine
  condition bits only. It does not read the permit or the binding.
- The judge is separately written MIND code, a second code shape over the same encoding.
  It does not import the model and calls none of its functions. No part of it is
  third-party work: the judge, the model and the texts have the same authors. A result
  of the judge is a result about the tables that it reads.

## Build and run

`MINDC` is the absolute path of the mindc 0.10.4 release. In this folder:

```sh
"$MINDC" check
"$MINDC" build --backend native
target/debug/pr25judge check <table> rules/part_a.tbl
target/debug/pr25judge test <table 0> rules/part_a.tbl ../gate/fixtures/judge
```

A table is the output of `../model/target/debug/pr25export table K` (221,184 lines).

## Modes

| Command | What it does |
|---|---|
| `pr25judge read <table>` | reads a table; a wrong line count or a bad digit is refused with one line that names the line |
| `pr25judge rules <rules>` | reads a rules file in the form of `rules/FORMAT.txt` |
| `pr25judge observer <rows>` | syntax check of observer rows (`rules/observer.tbl`); the rows are read, not applied |
| `pr25judge nine` | one-line test of the nine normal conditions (flags 0 to 8) |
| `pr25judge check <table> <rules>` | the judgement below; one result line |
| `pr25judge test <table 0> <rules> <fixtures>` | the red and green fixtures of `../gate/fixtures/judge/` on table 0 |
| `pr25judge product <table> <observer>` | Part B: the observer rows over the product search; the `B` line below |
| `pr25judge ptest <table 0> <observer> <fixtures>` | the Part B fixtures of `../gate/fixtures/judge/` on table 0 |
| `pr25judge graph <table> <base> <rules> <observer>` | both parts on a variant table, against the base table 0: one `K` line |
| `pr25judge gpatch <table 0> <fixtures> <patch>` | the mode `graph` on table 0 with a patch of the fixture folder applied |
| `pr25judge variants <folder> <fixtures> <record>` | the variant set below on `table_00.txt` to `table_23.txt` of the folder |

The modes `gpatch` and `variants` read `rules/part_a.tbl` and `rules/observer.tbl` of the
folder that they run in. The modes `product`, `graph` and `gpatch` exit 1 when a part
finds the table (an observer hit, or a Part A counterexample), else 0.

Exit status: 0 pass; 1 a refused input, a failed judgement or a failed test; 2 a bad
argument.

## The judgement of `check`

1. The table is read. A file that is not 221,184 lines of decimals is refused.
2. A FIFO breadth-first search runs from the initial state 1023, events 0 to 26 in order,
   with a parent table. It gives the number of states, the number of transitions (27 per
   state), the longest shortest witness, the census of the states by permit code, and the
   first transition that a row hits, with its property code and its trace of events.
3. The visited set is compared with the closed form for each of the 8,192 encodings.
4. Every row is applied to every record of the table (all 8,192 encodings, 27 events).
   A hit of a row of scope `all` is a violation. A hit of a row of scope `reach` is a
   violation when the state is in the visited set; on another encoding it is counted
   apart.
5. The NORMAL records from encodings outside the visited set are counted.
6. Progress: the states of the visited set from which a NORMAL output, and a PROTECTIVE
   output, stay reachable are counted.

The judgement holds when there is no counterexample, the two sets are equal, there is no
violation, there is no NORMAL record from outside the visited set, and both progress
counts equal the number of states. The result line is:

```
J rules <n> states <n> transitions <n> witness <n> census <n> <n> <n> <n> closed 8192 mismatch <n> safety <n> unnormal <n> progress <n> <n> cex <code> p<code> <n>
```

The last field pair is printed for each row of scope `reach`: the hits on encodings
outside the visited set. When the judgement fails, lines that start with `judge:` come
first and say why.

## Part B: the product search

A FIFO breadth-first search runs over the pairs (model state, observer state) from
(1023, 0), events 0 to 26 in order. Observer state 0: no admitted permit; 1: admitted
and not void; 2: action live. For each valid record the first `V` row in file order that
matches the observer state before the event, the event, the nine conditions before the
event (flags 0 to 8 of the state) and the output is the hit; the first `N` row that
matches gives the next observer state, and when no `N` row matches the state stays. The
row form is `rules/FORMAT.txt`, section OBSERVER ROWS. The result lines are:

```
B states <n> transitions <n> hits <n> H1 <n> H2 <n> H3 <n> H4 <n> first H<k>
B trace H<k> state <s> observer <g> event <e> output <o>: <events>
```

The second line is printed when a row hits: the first hit in visit order and its trace.
On model table 0 the search has 3,080 product states, 83,160 transitions and no hit.

## The variant set (mode `variants`)

For each table K of 1 to 23 one line:

```
K <k> A <code> <name> at <states> <transitions> length <n> trace <events> | S <states> <transitions> safety <n> | B <hits> H<p> trace <events> | D <all> <base> <own> | found <word>
```

`A`: the first counterexample of Part A on the table's own graph (`A 0`: none), with the
counts of the search when it was found and the trace length. `S`: the size of the own
graph and the violations of the scan of every record. `B`: the observer hits and the
first one. `D`: the records that differ from table 0, over all encodings, over the states
visited in table 0 and over the states visited in table K (a count of 0 is an equivalent
variant: for the graph variants 1 to 15 the line `K <k> is an equivalent variant` follows,
and the variant counts as not found). `found`: `AB`, `A`, `B`, `D` (a table difference
only) or `none`.

Variants 1 to 15 (the graph variants of v0.4) are compared with the record
`../expected/v04_record.txt`: the status `COUNTEREXAMPLE`, the property name and the trace
length (`R` lines). Variants 16 to 23 are judged with both parts and reported apart from
the 42 variants of v0.4; they are never summed with them. The rule-row mutants:
`observer_minus_h1.tbl` (the rows without H1) on variant 16, and each
`part_a_minus_<kk>.tbl` on the known-bad variants 1 to 23 (the variants that then pass
Part A are listed). The red control `v04_record_wrong.txt` (one changed trace length)
must give 14 of 15. The last line is `variants: pass` or `variants: fail`.

## Variant names

The record names the v0.4 variants; the tables are numbered. The judge uses this map
(`src/vset.mind`): 1 omit_commit_recheck, 2 omit_context_check, 3
omit_continuation_recheck, 4 allow_consumed_replay, 5 recovery_requires_mission_authority,
6 recovery_requires_logging, 7 to 15 omit_shared_ followed by obligations,
applicability, required_set, profile, evidence, context, mission_authority, gate_healthy,
recovery_ready (flags 0 to 8). For the variants 2 and 5 to 15 the trace of the table
invalidates the condition that the name gives (Note p3 names variant 9 and its trace).

## Fixtures

`../gate/fixtures/judge/README.txt` lists the red and green fixtures. A full table is not
committed: each changed table is a short patch of table 0 that the mode `test` applies,
or (for the table without PROTECTIVE output) a change that the mode `test` makes itself.

## Fold search and the fold variants

Mode `pr25judge foldbfs <F lines>` reads the lines `F <acc> <letter> <next>` (the fold
text of the model mode `range`; other lines are skipped), searches from the initial fold
state 5 over the letters 0 to 11 and prints `B <states> <transitions>`. A transition counts
when `<next>` lies in 0..7. On the model text it gives `B 6 72`. The hand tables
`../gate/fixtures/judge/fold_hand3.txt` (3 states, 36 transitions) and `fold_hand3_out.txt`
(one transition leaves the range: 3 states, 35) are the controls. The search started from
state 0 would reach 2 states and 24 transitions: the initial state of INTERFACE.md part A9
is 5.

The gate checks the 27 fold variants of v0.4 (the 25 slot variants, the variant that reads
STALE as PASS, the variant that admits the empty set) with the model mode `foldvar V`
against the specification `wordlist`, over the 271,453 words. What the data shows:

| group | variants | what differs | measured |
|---|---|---|---|
| slot variants that a word reaches | 1 to 5 | words of length 1 to 5 | 3421, 3420, 3409, 3330, 2839 words |
| slot variants that no word reaches | 6 to 25 | no word (no word of length 0 to 5 has a slot 5 to 24) | 0 words; 7 positional cases each (the letters 1, 2, 3, 8, 9, 10, 11 at the slot of the variant), found in the printed text of the model mode `foldpos V` against the P lines of `poslist` |
| STALE read as PASS | 26 | words | 5425 words |
| empty set admitted | 27 | words | 1365 words |

The 25 slot variants are one fault at 25 positions of a fold that has no position input;
the words of length 0 to 5 reach only the first 5 positions. The 9 helper variants
(graph variants 7 to 15, one omitted normal condition each) are one fault at 9
conditions; each differs from table 0 on 92 records. Two of the 6 supervisor variants are
coupled (the checker shares the model helper). With the 15 graph variants, 42 of 42.
