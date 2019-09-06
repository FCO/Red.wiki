When this variable is set to a true-ish value [Red](https://github.com/FCO/Red) will print the generated `SQL`s on the `$*OUT`.

```perl6
my $*RED-DEBUG = True;
Model.^create-table;
```

Output
```
SQL : CREATE TABLE model(
   id integer NOT NULL primary key 
)
BIND: []
```