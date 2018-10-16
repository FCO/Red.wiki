```perl6
use Red;

my $*RED-DEBUG = True;
my $*RED-DB = database("Mock");

$*RED-DB.when: :{
   rx/select/ => [{:10data}, {:20data}, {:30data}]
}

$*RED-DB.default-return = [{data => 1}, {data => 2}, {data => 3}];

model aaa { has Int $.a is column }.^create-table;

say aaa.^all.map: { .a }
```

Output:

```
SQL : CREATE TABLE aaa(
   a integer NULL
)
SQL : SELECT
   a as "data"
FROM
   aaa

(10 20 30)
```