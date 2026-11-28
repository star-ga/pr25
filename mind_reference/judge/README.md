# pr25judge: the Part A judge of a model table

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
- The judge is separately written MIND code, a second code shape over the same encoding.
  It does not import the model and calls none of its functions. The judge, the model and
  the texts have the same authors. A result of the judge is a result about the tables
  that it reads.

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

## Fixtures

`../gate/fixtures/judge/README.txt` lists the red and green fixtures. A full table is not
committed: each changed table is a short patch of table 0 that the mode `test` applies,
or (for the table without PROTECTIVE output) a change that the mode `test` makes itself.
