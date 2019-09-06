This is the variable where [Red](https://github.com/FCO/Red) the database connection.

```perl6
use Red;
my $*RED-DB = database "SQLite";
```

Its usage will be substituted for the usage of [`red-do()`]() and/or [`red-defaults()`]()