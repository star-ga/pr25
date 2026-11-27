# Malformed-input boundary (native MIND project `pr25boundary`)

One native project with two modes. Build it in this folder with the mindc 0.10.4
release of `../expected/compiler.txt`:

```
mindc check
mindc build --backend native
target/debug/pr25boundary                     # the 7,000 descriptor records
target/debug/pr25boundary list corpus/c29.lst # one line: L 1
```

Sources: `src/main.mind` (the descriptor classifier and the mode switch) and
`src/admit.mind` (the list admission). Both use i64 values only.

## Mode 1, no argument: the descriptor classifier

`boundary_verdict(shape_code, app_kind, app_value, verdict_kind, verdict_value)`
decides one canonical descriptor of one list entry. The descriptor says what a
Python value looked like (shape 0 = a two-field entry, 1 to 4 = other shapes;
kind 0 = integer, 1 = boolean-like, 2 = floating, 3 = text, 4 = null or other)
without carrying the Python object itself. Structural refusals come before
semantic refusals, and every refusal has its own code:

| code | name | records |
|---|---|---|
| 1 | ADMITTED | 1 |
| 2 | BAD_SHAPE | 5,600 |
| 3 | BAD_APPLICABILITY_TYPE | 1,120 |
| 4 | BAD_VERDICT_TYPE | 224 |
| 5 | BAD_APPLICABILITY_CODE | 32 |
| 6 | BAD_VERDICT_CODE | 12 |
| 7 | UNRESOLVED_APPLICABILITY | 4 |
| 8 | EMPTY_REQUIRED_SET | 4 |
| 9 | REQUIRED_NONPASS | 3 |

The program walks shape 0..4, app_kind 0..4, app_value -2..4, verdict_kind 0..4
and verdict_value -2..5 (7,000 descriptors) and prints one line per descriptor:
`case_index * 16 + code`. It exits 0 only when the count of each code is the
count in the table. The SHA-256 of the output is
`98f8794d9dca0f4c5de1e38d341006a4b21ecf3d3096de369972bc81d41cefe5`; that is row d
of `../expected/w0_digests.txt`, the record of the Python reference of the
same 7,000 descriptors (the row names the commit it comes from).

## Mode 2, `list <file>`: list-level strict admission

This mode reads one list in the list text form and decides it with the rule of
`strict_admission` in `../../reference_model/pr25_verify.py`. It prints one line
`L <code>` and exits 0. A bad argument (anything other than `list` and one file
name) or a file that cannot be read gives no output and exit 2.

The list text form:

- The file holds one entry per line. Each line is `A,V` and ends with one line
  feed (byte 10). A is the applicability code, V the verdict code.
- A and V are decimal fields: `0`, or an optional `-` then a digit 1-9 then at
  most 8 more digits. So `00`, `-0`, `+1`, `1.0`, an empty field and ten digits
  are not decimal fields.
- The file holds at most 4,096 bytes.

Codes, checked in this order; the first one that applies is the result:

| order | code | name | applies when |
|---|---|---|---|
| 1 | 14 | TOO_LONG | the file holds more than 4,096 bytes |
| 2 | 10 | BAD_BYTE | a byte is not 0-9, `,`, `-` or a line feed (anywhere in the file) |
| 3 | 13 | BAD_LINE_END | the file is not empty and does not end with a line feed, or it holds an empty line |
| 4 | 11 | BAD_FIELD_COUNT | a line does not hold exactly one comma |
| 4 | 12 | BAD_NUMBER | a field of a line breaks the decimal form |
| 5 | 20 | BAD_APPLICABILITY | an entry has A < 0 or A > 2 |
| 5 | 21 | BAD_VERDICT | an entry has V < 0 or V > 3 |
| 5 | 22 | UNRESOLVED | an entry has A = 2 |
| 5 | 23 | REQUIRED_NOT_PASS | an entry has A = 0 and V != 0 |
| 6 | 24 | NO_REQUIRED | no entry has A = 0 (the empty file gives 24) |
| 7 | 1 | ADMITTED | none of the above |

Steps 4 and 5 go through the lines in file order; on each line the codes are
checked in the order of the table (11 before 12; 20, 21, 22, 23). Step 4 is
complete for all lines before step 5 starts, so a syntax fault on a later line
comes before a value fault on an earlier line (case c43).

A list that passes steps 1 to 4 is admitted under the same conditions as in
`strict_admission` for a list of integer pairs: every A is 0, 1 or 2 and every V is 0..3; no A is 2;
every entry with A = 0 has V = 0; at least one entry has A = 0. The Python
function gives only `False` for a refusal; here each refusal has its own code.
The 4,096-byte bound and the syntax codes 10 to 14 are rules of the text form;
the Python function has no counterpart for them.

## The corpus

`corpus/cNN.lst` holds one case per file; `corpus/CASES.txt` gives one line
`cNN <expected code> <origin>` per case. There are 60 cases: 12 are byte forms of
malformed cases of the Python list in `pr25_verify.py` (the origin is that
Python case), 48 are structural. Every code of the table occurs at least once.
The expected codes were worked out by hand from the rules above. c26.lst and
c27.lst are data files of 1,024 lines each.

How a Python case becomes bytes: each pair is one line `A,V`; a top-level value
that is not a list (`7`, `'00'`) is written as its own bytes, with no line
structure and so no line feed; a float is written as Python writes it with
`str()` (`0.0`, `nan`).

Cases that fix the order of the codes: c26 (14 before 10), c41 (10 before 13),
c42 (13 before 11), c38 (11 before 12 on one line), c43 and c44 (syntax of a
later line before the values of an earlier line), c45 and c46 (syntax line by
line), c47 and c48 (values line by line), c49 (21 before 22), c50 (20 before
21), c52 (22 before 24). c23 and c24 fix the digit bound (ten digits are refused
as a number; nine digits are a number and are then refused as a verdict); c26
and c27 fix the byte bound.

To run every case:

```
while read -r id code origin; do
  got=$(target/debug/pr25boundary list corpus/$id.lst)
  [ "$got" = "L $code" ] || echo "MISS $id"
done < corpus/CASES.txt
```

All cases (bytes written with `\n` for a line feed, `\r` for a carriage return
and `\xNN` for any other byte that is not a visible character):

| case | bytes | code | origin |
|---|---|---|---|
| c01 | `7` | 13 | `7` |
| c02 | `00` | 13 | `'00'` |
| c03 | `0\n` | 11 | `[(0,)]` |
| c04 | `0,0,0\n` | 11 | `[(0,0,0)]` |
| c05 | `0,0\n99,1\n` | 20 | `[(0,0),(99,1)]` |
| c06 | `-1,0\n` | 20 | `[(-1,0)]` |
| c07 | `0,-1\n` | 21 | `[(0,-1)]` |
| c08 | `0,4\n` | 21 | `[(0,4)]` |
| c09 | `0.0,0\n` | 10 | `[(0.0,0)]` |
| c10 | `0,0.0\n` | 10 | `[(0,0.0)]` |
| c11 | `0,nan\n` | 10 | `[(0,float('nan'))]` |
| c12 | `0,0\n1,999\n` | 21 | `[(0,0),(1,999)]` |
| c13 | (empty file) | 24 | structural |
| c14 | `0,0` | 13 | structural |
| c15 | `0,0\n\n` | 13 | structural |
| c16 | `\n0,0\n` | 13 | structural |
| c17 | `\n` | 13 | structural |
| c18 | `0,0\r\n` | 10 | structural |
| c19 | `0,\x200\n` | 10 | structural |
| c20 | `+1,0\n` | 10 | structural |
| c21 | `00,0\n` | 12 | structural |
| c22 | `-0,0\n` | 12 | structural |
| c23 | `0,1234567890\n` | 12 | structural |
| c24 | `0,123456789\n` | 21 | structural |
| c25 | `-123456789,0\n` | 20 | structural |
| c26 | 4,097 bytes: 1,023 lines `0,0\n`, then `0,\x200\n` | 14 | structural |
| c27 | 4,096 bytes: 1,024 lines `0,0\n` | 1 | structural |
| c28 | `0,,0\n` | 11 | structural |
| c29 | `0,0\n` | 1 | structural |
| c30 | `0,0\n1,3\n` | 1 | structural |
| c31 | `1,2\n0,0\n` | 1 | structural |
| c32 | `,0\n` | 12 | structural |
| c33 | `0,\n` | 12 | structural |
| c34 | `-,0\n` | 12 | structural |
| c35 | `0-1,0\n` | 12 | structural |
| c36 | `--1,0\n` | 12 | structural |
| c37 | `0,-01\n` | 12 | structural |
| c38 | `00\n` | 11 | structural |
| c39 | `0,0\x00\n` | 10 | structural |
| c40 | `0,0\xff\n` | 10 | structural |
| c41 | `0,\x200` | 10 | structural |
| c42 | `0,0,0\n\n` | 13 | structural |
| c43 | `2,0\n00,0\n` | 12 | structural |
| c44 | `0,1\n0\n` | 11 | structural |
| c45 | `00,0\n0,0,0\n` | 12 | structural |
| c46 | `0,0,0\n00,0\n` | 11 | structural |
| c47 | `0,1\n2,0\n` | 23 | structural |
| c48 | `0,4\n-1,0\n` | 21 | structural |
| c49 | `2,9\n` | 21 | structural |
| c50 | `5,9\n` | 20 | structural |
| c51 | `2,0\n` | 22 | structural |
| c52 | `1,0\n2,0\n` | 22 | structural |
| c53 | `0,1\n` | 23 | structural |
| c54 | `0,3\n` | 23 | structural |
| c55 | `1,0\n` | 24 | structural |
| c56 | `1,3\n1,0\n` | 24 | structural |
| c57 | `3,0\n` | 20 | structural |
| c58 | `0,0\n2,0\n` | 22 | structural |
| c59 | `0,0\n0,2\n` | 23 | structural |
| c60 | `0,0\n\n0,0\n` | 13 | structural |

## Python cases with no byte form

A MIND function takes only integers, so the list mode works on a byte-level
form of a list, not on Python objects. These Python cases have no byte form of
their own, and the corpus has no case for them:

| Python case | reason |
|---|---|
| `None` | null has no writing in the list text form |
| `[None]` | the same: the element is null |
| `True` | a bool has no writing of its own; its number value 1 is the byte form of an integer |
| `{'app':0}` | the list text form has no mapping |
| `[(False,0)]` | a bool inside a pair: its number value 0 is the byte form of the integer 0 |
| `[(0,False)]` | the same, in the verdict field |
| `[(0,0),('0',0)]` | the bytes of the text `'0'` are the bytes of the integer 0, so its byte form is the list `0,0` `0,0`, which is admitted; the type refusal of Python has no counterpart in a text form |

The descriptor classifier of mode 1 is the place where these value kinds are
decided (kind 1 boolean-like, kind 3 text, kind 4 null or other, shape 1 a
top-level non-sequence).

## Bound

- This is a logical boundary of the finite reference model. It is not a
  production parser. It does not establish authenticity, applicability
  approval, obligation-ID completeness or the truth of physical evidence. It is
  not simulation, not hardware validation, not certification and not a physical
  robot safety proof.
- A second program, `../boundary_oracle/`, is written apart from this one by the
  same authors, as a second code shape. Both programs share their authors, the
  rule source (`strict_admission`), the list text form and this corpus, so an
  error in those shared parts is not found by comparing the two.
