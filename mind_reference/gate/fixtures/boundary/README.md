# Fixtures of G11 (malformed-input boundary)

Each folder is a tree laid out like the repository root, for `pr25gate <mindc> tree
<folder>`. Its `mind_reference/gate/PROJECTS.txt` names three projects: `boundary`,
`boundary_oracle` and `model`. Each project has its own `Mind.toml` with
`backend = "native"`.

- `boundary/` and `boundary_oracle/` are copies of the two programs of the repository,
  with one change in `classifier_code_swapped` or `list_code_swapped` (below). Each list
  folder holds 11 cases of the repository, one for each list code, with their lines of
  `CASES.txt`.
- `model/` is a small fixture program: mode `selfcheck` prints the five lines of
  `mind_reference/EXPECTED_OUTPUT.txt` of the tree, and mode `range` prints the line form
  of the model (192 F, 2 W and 6 M lines, then `T 104 104`) with fixed values. It lets
  G1 to G4 and G11 part 3 pass, so that the result of the tree comes from one part only.

| Tree | Change | Expected result |
|---|---|---|
| `classifier_code_swapped` | `boundary/src/main.mind`: the descriptor refusal codes 5 and 6 are swapped; each code is still counted by its constant, so the program exits 0 | G11 FAIL at part 1 (the first record differs at line 1: `6` against `5`); parts 2 and 3 PASS; G1 to G4 PASS; exit 1 |
| `list_code_swapped` | `boundary/src/admit.mind`: the list codes 22 and 23 are swapped | G11 FAIL at part 2 (4 cases: c51 and c53 of the corpus, c41 and c43 of the oracle cases); parts 1 and 3 PASS; G1 to G4 PASS; exit 1 |

The digest of part 1 is always read from `mind_reference/expected/w0_digests.txt` of the
repository, not of the tree.
