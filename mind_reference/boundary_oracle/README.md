# PR-25 boundary oracle (`pr25boracle`)

A second MIND program for the malformed-input boundary of the PR-25 reference model.
It is written separately from the classifier in `../boundary/`, from the rule text
and from the Python reference of the boundary, so that the two programs can be
compared record by record. It is a second code shape, not a separate derivation: the
same authors wrote both programs, and the two programs share these parts:

- the descriptor order and the descriptor refusal codes 1 to 9 (from the Python
  reference of the boundary, including its refusal accounting);
- the list text form and the list result codes, with their order (from the rules of
  `strict_admission` in `../../reference_model/pr25_verify.py`);
- the output form of each mode (below).

A defect in a shared part, for example a wrong rule order in the text that both
programs read, is not found by a comparison of the two programs.

It builds with the public `mindc 0.10.4` release on the native backend
(`mindc build --backend native`; `Mind.toml` sets `backend = "native"`).

```
Mind.toml
src/main.mind      argument dispatch
src/desc.mind      the 7,000 descriptors, their rules, the refusal accounting
src/list.mind      strict admission of a list in text form
src/text.mind      number output, the mode word, a whole-file read; no boundary rule
cases/             hand cases of the list form: cNN.lst and CASES.txt
```

## Modes

| Arguments | Output | Exit |
|---|---|---|
| none | 7,000 lines, one record `case_index * 16 + code` each | 0; 3 when the refusal accounting fails (then no record is printed) |
| `list <file>` | one line `L <code>` | 0 |
| anything else, or a file that cannot be read | nothing | 2 |

The output of the mode with no argument has the SHA-256
`98f8794d9dca0f4c5de1e38d341006a4b21ecf3d3096de369972bc81d41cefe5`.

## Descriptors

A descriptor is five integers: shape, applicability kind, applicability value,
verdict kind, verdict value. Case order: shape 0..4 (outermost), applicability kind
0..4, applicability value -2..4, verdict kind 0..4, verdict value -2..5 (innermost).
A shape other than 0 stands for an entry that is not a pair, and a kind other than
0 for a field that is not an integer.
The code of a case is the code of the first rule that refuses it:

| Code | Name | Refused when | Count |
|---|---|---|---|
| 2 | BAD_SHAPE | shape != 0 | 5,600 |
| 3 | BAD_APPLICABILITY_TYPE | applicability kind != 0 | 1,120 |
| 4 | BAD_VERDICT_TYPE | verdict kind != 0 | 224 |
| 5 | BAD_APPLICABILITY_CODE | applicability value out of 0..2 | 32 |
| 6 | BAD_VERDICT_CODE | verdict value out of 0..3 | 12 |
| 7 | UNRESOLVED_APPLICABILITY | applicability value = 2 | 4 |
| 8 | EMPTY_REQUIRED_SET | applicability value = 1 (no required entry) | 4 |
| 9 | REQUIRED_NONPASS | applicability value = 0 and verdict value != 0 | 3 |
| 1 | ADMITTED | no rule refuses | 1 |

The program counts the codes of the 7,000 cases and compares the counts with the
column "Count" before it prints a record.

## List text form

One file. Each line is one entry `A,V` and ends with one line feed. A field is `0`,
or an optional `-`, then a digit 1-9, then at most 8 more digits. The first code
that applies is the result:

| Code | Name | When |
|---|---|---|
| 14 | TOO_LONG | the file is over 4,096 bytes |
| 10 | BAD_BYTE | a byte that is not 0-9, `,`, `-` or line feed, anywhere in the file |
| 13 | BAD_LINE_END | the file does not end with a line feed, or it holds an empty line |
| 11 | BAD_FIELD_COUNT | first pass, line by line: a line without exactly one comma |
| 12 | BAD_NUMBER | first pass, same line: a field that breaks the field form |
| 20 | BAD_APPLICABILITY | second pass, line by line: A < 0 or A > 2 |
| 21 | BAD_VERDICT | second pass, same line: V < 0 or V > 3 |
| 22 | UNRESOLVED | second pass, same line: A = 2 |
| 23 | REQUIRED_NOT_PASS | second pass, same line: A = 0 and V != 0 |
| 24 | NO_REQUIRED | no line with A = 0 (the empty file too) |
| 1 | ADMITTED | none of the above |

The first pass looks at every line before the second pass starts. In each pass the
lines are read in file order, and on one line the codes are tried in table order.
The program gets this result in one scan over the bytes. An automaton reads each
field, and each line feed gives the line its code. A code of the first pass wins
over a code of the second pass, and in one pass the earlier line wins.

## Hand cases

`cases/CASES.txt` has one line `cNN <expected code> <origin>` for each file
`cases/cNN.lst` (51 cases; every list code has at least one). Origin tokens:
`rule:` one rule, `order:` which of two codes wins, `size:` the size bound, and
`py:` the byte form of a malformed case of `strict_admission` in
`../../reference_model/pr25_verify.py` (7 cases). The other malformed Python cases
(an object that is not a list, an entry that is not a pair, bool, float and NaN
fields, a string field) are not in this set.

## Build and check

From this folder, with the pinned compiler of `../expected/compiler.txt` in `MINDC`:

```sh
"$MINDC" check && "$MINDC" build --backend native
./target/debug/pr25boracle | sha256sum
while read -r id code origin; do
  [ "$(./target/debug/pr25boracle list "cases/$id.lst")" = "L $code" ] || echo "MISS $id"
done < cases/CASES.txt
```

The first command prints the SHA-256 above. The loop prints nothing when every
hand case gives its expected code.

## Bound

These are results on the logical reference model only: not simulation, not hardware
validation, not certification, not a proof of physical robot safety. The list form
is a model boundary for finite lists of declared codes. It does not establish
authenticity, applicability approval, completeness of obligation identifiers or the
truth of physical evidence, and it is not a production parser.
