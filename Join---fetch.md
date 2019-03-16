DEPRECATED 

```perl6
Post
   .fetch({
      .comments
   })
   .where({
      .author.name eq "FCO"
   })
;
```