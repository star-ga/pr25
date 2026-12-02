Fixtures of the judge (mind_reference/judge). The mode `pr25judge test <table 0> <rules> <this folder>`
runs all of them on table 0 of the model; each must give the result below.

Patch files (*.patch) state a changed table in a few lines. Lines:
  # ...                       a comment
  set <line> <old> <new>      line <line> of table 0 must hold <old>; it becomes <new>
  cut <line> <old>            line <line> of table 0 must hold <old>; it is removed
  add <line> <old> <new>      line <line> of table 0 must hold <old>; it stays and a line <new> follows it
Line numbers are those of table 0 and are strictly ascending. Line 27 * s + e + 1 is the record of state s and event e.

table_short.patch        221,183 lines: refused at line 221184
table_xbyte.patch        one x byte: refused at its line
table_long.patch         221,185 lines: refused at line 221185
planted_01 .. 11.patch   one changed record each: a violation of that property and of no other
part_a_minus_01 .. 11.tbl  the rules file without the row of that code (checked byte for byte):
                         the planted table of that code then passes grant safety
closed_minus_one.txt     a closed-form set without encoding 1023: the set check fails at 1023
unreach_normal.patch     NORMAL from one encoding outside the reachable set: counted as 1
consumed_no_issue.patch  issue never succeeds from CONSUMED: the NORMAL progress count drops
observer_good.tbl        a syntax sample in the observer row form: 6 rows and 2 sets are read
observer_bad_1 .. 9.tbl  each refused at its last line, with the reason of its comment line
rules_bad.tbl            a rules file with codes out of order: refused at line 3 with reason 15
(no file)                no PROTECTIVE output: the test mode makes it from table 0 (every PROTECTIVE
                         output becomes NONE); only the PROTECTIVE progress count fails

Part B (the observer rows ../../../judge/rules/observer.tbl over the product search). The mode
`pr25judge ptest <table 0> <observer rows> <this folder>` runs these on table 0:
planted_h1 .. h4.patch   one changed record each: the first observer hit in visit order is H1 .. H4
observer_minus_h1.tbl    the observer rows without every V row of H1 (checked line for line): it finds
                         no H1 on planted_h1.patch; with it, model table 16 passes both parts
observer_minus_h3b.tbl   the observer rows without the row V H3 * !start_cont_replay * 1: it finds no
                         H3 on planted_h3.patch (that row is the only row that hits there)
The mode `pr25judge variants <folder of table_00 .. table_23> <rules> <observer rows> <this folder>
<v0.4 record>` reads these as red controls:
v04_record_wrong.txt     the v0.4 record with one changed trace length (omit_shared_profile 4): 14 of
                         the 15 graph variants equal it
The mode `pr25judge gpatch <table 0> <this folder> <patch> <rules> <observer rows>` reads:
g09_nothing.patch        one changed record of an encoding outside the reachable set: neither part
                         finds the table (it differs from table 0 in 1 record)
coupled_fail.txt         a coupled line with FAIL: the line check of the omitted required-set variant
                         refuses it

Fold and admission controls of G10 (data; every run of G10 uses them):
fold_hand3.txt           hand fold table of 3 states (5, 6, 7), 36 transitions: `foldbfs` gives B 3 36
fold_hand3_out.txt       the same with one transition out of range: `foldbfs` gives B 3 35
e2e_changed.patch        line 2 of the e2e text (an admitted word) changed from 1 to 0: one mismatch, the word A 1 0 0
wordlist_flipped.patch   line 2 of the wordlist flipped from 1 to 0: one mismatch against the model words
Patch form: `# comment`, `set <line> <old> <new>` (the last field of the line is the byte <old>; it becomes <new>).
