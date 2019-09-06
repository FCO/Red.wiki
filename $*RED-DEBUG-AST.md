When this variable is set to a true-ish value [Red](https://github.com/FCO/Red) will print the generated `AST` on the `$*OUT`.

```perl6
my $*RED-DEBUG-AST = True;
Model.^create: :42id
```

Output
```
Red::AST::Insert:
    id
```