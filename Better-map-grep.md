timotimo gave me a very good idea of how to make maps and greps much better (https://colabti.org/irclogger/irclogger_log/perl6?date=2018-11-12#l1058) so, now there are a branch (https://github.com/FCO/Red/tree/better-clouser-runner) with the beginning of its implementation. with this commit its now possible to do it:

```perl6
use Red;

model M is table<mmm> {
   has Str $.a is column;
   has Bool $.b is column;
}

my $*RED-DB = database "SQLite";
M.^create-table;
my $*RED-DEBUG = True;

say M.^all.map: { .a if .b }
# say M.^all.map: { next unless .b; .a } # the same
```

and that will run:

```sql
SELECT
   mmm.a as "data"
FROM
   mmm
WHERE
   not (b == 0 OR b IS NULL)
```