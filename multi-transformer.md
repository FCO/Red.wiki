DEPRECATED 

```perl6
multi bla(Str $varchar     --> CustomType) { CustomType.new: $varchar.split: "," }
multi bla(CustomType $data --> Str       ) { $data.Str }


model Bla {
   has CustomType $.bla is column{ :type<varchar>, :transformer(&bla) }
}
```