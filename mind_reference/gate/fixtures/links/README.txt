Fixtures of the mode `links` of pr25gate. Each folder holds a SHA256SUMS.txt and the
files that it names. Run from mind_reference/gate:
  target/debug/pr25gate <mindc> links fixtures/links/<folder>
good     exit 0: relative links (with and without an anchor, an image, a link up one folder),
         http, https, mailto and anchor links, and a dead link inside a fenced block (not read)
bad      exit 1: README.md line 3 links to docs/missing.md, which is not a listed file
bad_up   exit 1: README.md line 2 links to ../outside.md, which leaves the tree
The mode does not read Markdown files below mind_reference/gate/fixtures/ of a tree.
