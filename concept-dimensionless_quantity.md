 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
a type with a numeric value, existing in a dimensionless universe.<br/>
The c++ [inbuilt arithmetic types](https://en.cppreference.com/w/c/language/arithmetic_types) are models of dimensionless_quantity.<br/>
https://en.wikipedia.org/wiki/Dimensionless_quantity

### Notation

| type | model of | notes  |
|------|---------|--------|
| N   | dimensionless_quantity | |

| value | type  | notes |
|-------|-------|-------|
| n1    | N     |  |
| n2    | N     |  |
| nres  | N     | local result  |


#### Requires 

| concept | notes
| --- | --- |
| [scalar](https://github.com/kwikius/pqs/wiki/concept-scalar)\< _**N**_ >  | |

| type_function | result | notes |
|---|---|---|
| [get_dimension](https://github.com/kwikius/pqs/wiki/type_function-get_dimension)\< N > | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) | |

| function  | result | notes
|---|---|---|
| n1 × n2 | nres | |
| n1 / n2 | nres | |
| n1 + n2 | nres | |
| n1 - n2 | nres | |

#### References
https://en.wikipedia.org/wiki/Dimensionless_quantity
