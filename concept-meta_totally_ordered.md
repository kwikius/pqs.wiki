 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
a set of types that are compile time totally ordered <a href="#note1" id="note1back"><sup>1</sup></a>.

### Notation

| type | model of | notes |
|------|----------|-------|
| TL,TR | meta_totally_ordered<TL,TR> | |

#### Requires 

| type_expression | result | notes |
|-----------------|--------|-------|
| binary_op< TL ,less, TR > | boolean_constant | | 
| binary_op< TL ,equal_to, TR > | boolean_constant |  |

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Total_order