```perl6
sub inflate(Str $varchar     --> CustomType) { CustomType.new: $varchar.split: "," }
sub deflate(CustomType $data --> Str       ) { CustomType.Str }

model Bla {
   has CustomType $.bla is column{ :type<varchar>, :&inflate, :&deflate }
}
```