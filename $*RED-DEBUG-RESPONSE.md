When this variable is set to a true-ish value [Red](https://github.com/FCO/Red) will print the generated the response from the `SQL query` on the `$*OUT`.

```perl6
my $*RED-DEBUG-RESPONSE = True;
Model.^create: :42id
```

Output
```
{id => 42}
```