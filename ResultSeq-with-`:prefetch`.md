DEPRECATED 

```perl6
Post
   .where: {
      .author.name eq "FCO"
   }, :prefetch{
      .coments,
      .author.posts-coments.values
   }
;
```