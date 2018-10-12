```
$ perl6 -Ilib -MRed -e '

my $*RED-DEBUG = True;
my $*RED-DB = database "Mock";

model aaa { has Int $.a is column }.^create-table;

$*RED-DB = database "Mock",
   :should-return[{:1data}, {:2data}, {:3data}],
   :should-run(qq[SELECT a as "data" FROM aaa]
);

say aaa.^all.map: { .a }
'
SQL : CREATE TABLE aaa(
   a varchar(255) NULL
)
SQL : SELECT
   a as "data"
FROM
   aaa

(1 2 3)
```