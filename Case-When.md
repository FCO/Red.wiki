With the same idea from [better map grep](https://github.com/FCO/Red/wiki/Better-map-grep) now its possible to use CASE/WHEN directly from `.map`. For example:

```perl6
use Red;

model M is table<mmm> {
   has Str $.a is column;
   has Int $.b is column;
   has Str $.c is column;
}

my $*RED-DB = database "SQLite";
M.^create-table;

say M.^all.map: { .b < 10 ?? .a !! .c }
```

that runs:

```sql
SELECT
   CASE 
      WHEN not b < 10 THEN c
      WHEN b < 10 THEN a
   END
    as "data"
FROM
   mmm
```