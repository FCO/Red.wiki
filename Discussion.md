new example on [#17](https://github.com/FCO/Red/issues/17):
```perl6
model Artist {
   has UInt   $.id is column{ :id };
   has CD     @.cds is relationship{ .artist-id };
   has Tracks @.tracks = $!cds.flatmap: *.tracks;
}
```
