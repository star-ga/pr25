Fixtures of the mode `claims` of pr25gate. words.txt holds two made-up entries (one word,
one phrase with one space). Run from mind_reference/gate:
  target/debug/pr25gate <mindc> claims fixtures/claims/<folder> fixtures/claims/words.txt
good   exit 0: clean.txt has no hit; skipped.pdf holds the word and is not read (.pdf)
bad    exit 1: hit.txt:3: zorblax (written ZorBlax in the text) and note.md:3: quux frobnicate
       (written Quux Frobnicate); note.md line 2 has two spaces in the phrase and is no hit
