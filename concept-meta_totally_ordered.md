 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
a type that allows compile time sorting <br/>
https://en.wikipedia.org/wiki/Total_order

### Notation

| type | model of | notes |
|------|----------|-------|
| TL,TR | meta_totally_ordered<TL,TR> | |

#### Requires 

| type_expression | result | notes |
|-----------------|--------|-------|
| binary_op< TL ,less, TR > | boolean_constant | | 
| binary_op< TL ,equal_to, TR > | boolean_constant |  |

#### References
https://en.wikipedia.org/wiki/Total_order