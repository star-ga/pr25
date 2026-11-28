# pr25spec: a second code shape of the transition table

`pr25spec` is a second code shape of a transition table that is derived from the
model; it is not independent of the model. It reads the rule rows of a rules folder
(`rules/`, row language `rules/FORMAT.txt`) at run time and holds no rule in its code.
The rows were written from `model_step` of the model source and name its lines, so the
rows are a second form of the model rules, not a separate source of them. When the
tables of this program equal the tables of the model, this shows that the rows encode
the model. It does not show that the rules are right.

Scope: a finite logical reference model. These are logical reference-model results
only: not simulation, not hardware validation, not certification and not a physical
robot safety proof. The 25 families are candidate requirement families; "25" is not
claimed complete or minimal.

## What it shares with the model

| Shared | How |
|---|---|
| the state encoding | the codes and forms of `../INTERFACE.md` part A (state, flags, permit, binding, events, outputs, step result, initial state, letters, word form) |
| the author | the rows were derived from the model by the author of the model, and this program comes from the same repository |
| the machine | the same compiler (`mindc 0.10.4`, native backend) and the same machine run both programs |

It holds no model code: no source file here imports a module of the model. `src/io.mind`
is a byte copy of `../gate/src/io.mind` (byte strings, files, decimal, SHA-256).

## Build and run

`MINDC` is the absolute path of the mindc 0.10.4 release (see `../README.md`). In this
folder:

```sh
"$MINDC" check
"$MINDC" build --backend native
target/debug/pr25spec hand rules
target/debug/pr25spec table rules 0 | sha256sum
```

## Modes

Arguments are decimal. A bad argument gives no output and exit 2. A rules file that
breaks `FORMAT.txt` gives one line `spec: refused <file> line <n>` and exit 3 (line 0:
the file as a whole, for example a missing final line feed or a byte that is not
printable ASCII). A rules folder that cannot be opened gives one line
`spec: cannot open the rules folder <dir>` and exit 3. These lines go to standard output.

| Command | Output |
|---|---|
| `table <rules dir> K` | K = 0..23: the 221,184 records of variant K in the form of `../INTERFACE.md` A11 |
| `why <rules dir> s e K` | the id of the row that fires for state s and event e in variant K, or `none` (step 4 of `FORMAT.txt`) |
| `fires <rules dir>` | variant 0: `S <states> <transitions>` reachable from the initial state 1023, one line `R <id> <count>` per base row (the reachable transitions it fires), `N <count>` (reachable transitions that no row matches), then `Z <id>` for each row with count 0 |
| `claims <rules dir>` | test, exit 1 on a failure: the reachable set of variant 0 has 3,078 states and equals the closed form of `../INTERFACE.md` A8; in variants 0 to 23 no pair (s, e) matches two rows |
| `hand <rules dir>` | test, exit 1 on a failure: ten transitions of variant 0 worked by hand; for each, `src/hand.mind` names what the Verification Note v0.4 (page 3) states, what part A gives, and the part B row (or step 4 of `FORMAT.txt`) that gives the other values |
| `words` | one line `E <words> <admitted>`: the set definition of the Paper over all words of lengths 0 to 5 |
| `positional` | one line `E <cases> <admitted> <distinct sequences>`: the set definition over the 302 positional cases |
| `wordlist` | 271,453 lines `W <length> <word> <a>`, one per word: lengths 0 to 5, then word value 0 to 12^length - 1; a = 1 when the set definition admits the word, else 0 |
| `poslist` | 302 lines in the order of the cases: 300 lines `P <position> <letter> <a>` (position 0 to 24, then letter 0 to 11), then `Q 300 <a>` (all 25 entries N/A) and `Q 301 <a>` (the empty sequence) |
| `handwords` | test, exit 1 on a failure: 12 words of lengths 0 to 3 and 6 positional cases worked by hand from the set definition, with the page of the Paper named per case in `src/hand.mind` |

The variant K rule set is `base.tbl` after the change lines of `vKK.tbl`. The rows of
variants 16 to 23 name the definitions of `../INTERFACE.md` part B, section B4.

## The specification fold

`words`, `positional`, `wordlist` and `poslist` test the set definition of the Technical
Paper v0.4 on each word; they run no fold state. `wordlist` and `poslist` print the value
of each word and case; `words` and `positional` print the counts of the same values. A word (letters 0 to 11, letter = 4 * applicability +
verdict) is admitted exactly when no applicability is UNRESOLVED, at least one
obligation is REQUIRED, and every REQUIRED verdict is PASS (Paper p15; p3, section
2.3: an empty required set does not pass). The 302 positional cases are 300 vectors of
25 entries (every entry REQUIRED and PASS, except one position with one of the 12
letters), one vector of 25 N/A entries, and the empty sequence (Paper p15; Note p3,
section 4).

Results of this program:

| Mode | Line |
|---|---|
| `words` | `E 271453 2541` |
| `positional` | `E 302 125 278` |
| `wordlist` | 271,453 lines; 2,541 of them end with ` 1` |
| `poslist` | 302 lines; 125 of them end with ` 1`; the two `Q` lines are `Q 300 0` and `Q 301 0` |
| `fires rules` | `S 3078 83106`; rows b09 and b11 fire on no reachable transition |

## Tests and their negative controls

- `hand`: ten cases. The Note states one point per case (a trace step, a permit that
  is not ACTIVE, or an output) and no complete next state. The other values come from
  part A (flag action, closed form) and from named rows of part B, for example row b08
  for the CONSUMED permit and the PROTECTIVE output of case 3. Those values test that
  the reader applies the rows as they are written; they do not check the rows against
  the Note. A rules copy in which row b02 gives output 0 in place of 1 fails case 2.
- `handwords`: twelve words and six positional cases, each worked from a named page of
  the Paper (p15, the set definition; p3, section 2.3; p4, section 3.3). A copy of
  `src/fold.mind` in which one letter class is changed fails it: UNRESOLVED that does
  not block, N/A read as REQUIRED, FAIL and UNKNOWN read as PASS, or STALE read as N/A.
- `claims`: a rules copy with two extra rows for replay in variant 5 gives 4 pairs that
  match two rows; a rules copy in which row b10 keeps the binding reaches 4,098 states.
- The gate G5 and G6 of `../gate/src/g05.mind` compare `table` with the model tables.
  Their committed negative control is `../gate/fixtures/spec/one_row/`: a rules folder in
  which row b10 of `base.tbl` gives output 1 in place of 0. It must give the first
  differing record `0 7 0 1 b10` (s, e, model value, spec value, row id).

## Files

```
Mind.toml        package pr25spec, backend native
src/main.mind    modes and arguments
src/rules.mind   reader of the row language (rows, change lines, rule sets)
src/step.mind    the step result of a rule set (FORMAT.txt, steps 1 to 4)
src/modes.mind   table, why, fires, claims
src/fold.mind    the set definition: words, positional, wordlist, poslist
src/hand.mind    the ten transitions, the words and the positional cases worked by hand
src/io.mind      byte copy of ../gate/src/io.mind
rules/           FORMAT.txt, base.tbl, v01.tbl to v23.tbl (also shown in ../INTERFACE.md part B)
```
