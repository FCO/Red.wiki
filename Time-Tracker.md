model Person { ... }

model Track {
   has UInt $!id is serial;
   has UInt $!person-id is referencing( *.name, :model<Person> );
   has Person $.person is relationship{ .person-id };
   has Instant $.time is column;
}

model Person {
   has Str $.name is id;
   has     @.tracks is relationship( *.person-id, :model<Track>);

   method total {
      @!tracks.sort(*.time).batch(2).map({ .[1].time - .[0].time }).sum
   }
}

my $*RED-DB = database "SQLite";

Person.^create-table;
Track.^create-table;

my $*RED-DEBUG = True;

my \fernando = Person.^create: :name<Fernando>;
fernando.tracks.create: :time(now - 2000);
fernando.tracks.create: :time(now - 1000);
fernando.tracks.create: :time(now - 500);
fernando.tracks.create: :time(now);

say fernando.total