* Join
   1. [Join - fetch](https://github.com/FCO/Red/wiki/Join---fetch)
   1. [ResultSeq - prefetch](https://github.com/FCO/Red/wiki/ResultSeq-with-%60:prefetch%60)
* Custom inflate/deflate
   1. [trait](https://github.com/FCO/Red/wiki/trait-column-inflate-deflate)
   1. [multi transformer](https://github.com/FCO/Red/wiki/multi-transformer)
* goal example:
   1. ```Customer.all.grep({ .orders.price.sum > 1000 })```
   1. ```Customer.all.grep({ .orders.map( *.price ).sum > 1000 })```

   *([this commit](https://github.com/FCO/Red/commit/1297695a36c0574d587d1c1e8008851580204c96) is the beginning of the implementation of the second option)*