Fixtures of the mode `sums` (and `sums-write`) of pr25gate. Each folder holds a
SHA256SUMS.txt and the files that it names. Run from mind_reference/gate:
  target/debug/pr25gate <mindc> sums fixtures/sums/<folder>
good          exit 0: right hashes, names in byte order (B.txt, b-x.txt, b.txt, b/c.txt)
bad_hash      exit 1: one byte of b.txt changed after the sums were written (line 3 differs)
bad_order     exit 1: the lines of b-x.txt and b.txt are swapped (line 2 differs)
bad_missing   exit 1: the file gone.txt is listed and is not there (cannot read gone.txt)
bad_dotdot    exit 1: the listed path is ./../x.txt, which leaves the folder (refused)
`sums-write` on bad_order writes the good order, and `sums` then exits 0 (run it on a copy).
