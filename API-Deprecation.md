Current version of the API is 1. Some features will be deprecated in the next version. They are listed here.

## `is referencing`

On `:api<2>` the [`referencing` trait](https://github.com/FCO/Red/blob/3ab865e4f17185682ff4ebcaf09a6767181c79bf/lib/Red.pm6)
```perl6
has $!ref is referencing{ Model.id }
```
will be deprecated in favor of
```perl6
has $!ref is referencing( *.id, :model<Model> )
```