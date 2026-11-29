# Per-source-file evidence (gate G14)

Each `.mic3` file in this folder is the mic@3 evidence of one MIND source file of this
repository, written by the `mindc 0.10.4` release in the folder of its project:

```sh
mindc src/<stem>.mind --emit-evidence <stem>.mic3
```

Each `.mic3` file is a per-source-file, hash-anchored record of the compiled IR body. It is not signed. Its provenance fields (schema, substrate, toolchain) are not authenticated. It does not bind the native ELF or the composed program.

The trace hash covers the IR body only. The fields after the IR body (the MAP epilogue)
are outside the trace hash; the file is pinned by its SHA-256 in `SHA256SUMS.txt`, and
gate G14 compares every byte with a second emit.

The evidence describes compiled MIND code of the finite reference model and its checks:
logical reference-model results only. It is not simulation, not hardware validation, not
certification, and not a physical robot safety proof.

## Files

| File | Content |
|---|---|
| `<project>/<stem>.mic3` | the evidence of `mind_reference/<project>/src/<stem>.mind` |
| `TRACE_HASHES.txt` | one line `evidence.<project>.<stem>.trace_hash <hex>` per file, with each `/` of the project written as `.`; keys in byte order |
| `../gate/EVIDENCE_FILES.txt` | the list: one line `<project> <file> <class>` per `.mind` file in `src/` of each project of `../gate/PROJECTS.txt` |

## Classes

`mindc 0.10.4` classes a source file as `nondeterministic` when it calls a system call or
a file read, or calls a project module that does. Such a file needs
`--allow-nondeterministic` to emit, and `mindc verify --require-deterministic` exits 1 on
it ("artifact is nondeterministic (re-derived from the hashed body)"). Here these are the
files that read or write files, list folders or start programs, or call such a module
(parts of the gate, the packer and both boundary programs). For a `deterministic` file
the flag does not change one byte. The class of each file is pinned in
`EVIDENCE_FILES.txt`.

## What G14 checks

1. `EVIDENCE_FILES.txt` names each `.mind` file in `src/` of each project once, names no
   other file, and `src/` holds no folder or link.
2. For each listed file: the emit exits 0 (in the project folder, into the `target/`
   folder that `mindc build` makes); its bytes equal the committed `.mic3` file;
   `mindc verify` of the committed file exits 0 in its class (deterministic:
   `--require-deterministic` exits 0; nondeterministic: plain `verify` exits 0 and
   `--require-deterministic` exits 1).
3. The trace hashes of the run, written as above, equal `TRACE_HASHES.txt` byte for byte.

## Writing the evidence again

A changed source file changes its own evidence, and G14 goes red until the evidence is
written again. From `mind_reference/gate`, after a build of each project (the gate run
builds them in G1):

```sh
target/debug/pr25gate "$MINDC"
target/debug/pr25gate "$MINDC" evidence-write
```

`evidence-write` checks the list, emits and verifies every file, and only when all pass
writes each `.mic3` file and `TRACE_HASHES.txt`. It writes only into folders that exist:
a new project needs its folder `mind_reference/evidence/<project>/`, made by hand, and its
lines in `EVIDENCE_FILES.txt`. Then the changed files get their `SHA256SUMS.txt` lines.

## Limits

- An imported module that changes does not change the evidence of the file that imports
  it (measured on a project of three modules: the evidence of `main.mind` stays
  byte-equal when only `model.mind` changes). It changes the evidence of the module file
  itself, so the set of per-file evidence changes (fixture
  `../gate/fixtures/evidence/import_pair`).
- `mindc verify` alone accepts a changed byte in the MAP epilogue: with the toolchain
  value changed from `0.10.4` to `0.10.5` it exits 0, also with `--require-deterministic`
  (fixture `../gate/fixtures/evidence/flipped_epilogue`). The byte compare of G14 finds it.
- When the working folder is not the project folder, `mindc` finds the project of a file
  with a local import only inside a git work tree; G14 therefore emits in the project
  folder.
- G14 compares with one compiler on one machine: the compiler whose SHA-256 is on line 2
  of `../expected/compiler.txt` (gate G0).

The trace hash covers the IR body only. The MAP records of an unsigned artifact are pinned by the SHA-256 of the file. The artifact is not signed.
