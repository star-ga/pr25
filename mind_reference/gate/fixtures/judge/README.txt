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
