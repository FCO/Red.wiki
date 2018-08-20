This sample is based on [DBIx::Class CD example](https://metacpan.org/source/RIBASUSHI/DBIx-Class-0.082841/examples/Schema/MyApp/Schema/Result) and **it's NOT working yet!!!**

`lib/Track.pm6`
```perl6
use Red;

model CD { ... }
model Artist { ... }

model Track {
   has Uint:D  $.id       is column{ :id };
   has Uint    $.cd-id    is referencing{ CD.id };
   has Str     $.title    is column;
   has CD      $.cd       = .^relates: { ::?CLASS.cd-id };
   has Artist  $.artist   = $!cd.artist;

   ::?CLASS.^add-unique-constraint: { .cd-id, .title };
}
```

`lib/CD.pm6`
```perl6
use Red;
use Track;

model Artist { ... }

model CD {
   has UInt:D           $.id          is column{ :id };
   has UInt             $!artist-id   is referencing{ Artist.id };
   has Str              $.title       is column;
   has UInt             $.year        is column;
   has Artist           $.artist      = .^relates: { ::?CLASS.artist-id }, :prefetch;
   has Track::ResultSeq $.tracks      = .^relates: { .cd-id };

   ::?CLASS.^add-unique-constraint: { .artist-id, .title };
}
```

`lib/Artist.pm6`
```perl6
use Red;
use CD;

model Artist {
   has UInt:D        $.id    is column{ :id };
   has Str:D         $.name  is column{ :unique };
   has CD::ResultSeq $.cds   = .^relates: { .artist-id };
}
```