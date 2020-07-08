  | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description 
Instantiable signature of an abstract physical quantity with dimensional algebra operations.

A dimension is a [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) , 
a [dimension_list](https://github.com/kwikius/pqs/wiki/type_template-dimension_list) or a 
[custom_dimension](https://github.com/kwikius/pqs/wiki/concept-custom_dimension).

https://en.wikipedia.org/wiki/Dimensional_analysis<br/>
https://en.wikipedia.org/wiki/Quantity_calculus

### Notation
| type | model of | notes |
|---|---|---|
| D | dimension | |
| D1 | dimension | |
| D2 | dimension | |
| Dres | dimension | |
| Ds | simple_dimension | |

| value | type | notes |
|---|---|---|
| d | D | |
| d1 | D1 | |
| d2 | D2 | |
| dres | Dres | local result |

#### Requires 

| inline_constant | type | value |
|---|---|---|
| is_dimension\< D > | bool | true |

| type_function |  result | notes |
|---|---|---|
| get_simple_dimension\<D > | Ds | |

#### Provides

| concept | notes |
|---|---|
| dimension\< D > | |

| expression | requires | result type | notes |
|---|---|---|---|
| d1 * d2  |  d1 != [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless){} / d2 | dres | constexpr |
| d1 * d2  |  d1 == [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless){} / d2 | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) |  constexpr|
| d1 / d2  |  d1 !=  d2 | dres | constexpr |
| d1 / d2  |  d1 ==  d2 | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) | constexpr |
| d * [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless){}  |  | d | constexpr|
| d / [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless){}  |  | d | constexpr |
| [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless){} * d   |  | d | constexpr |
| [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless){} / d   |  | dres | dres is inverse dimension of d, constexpr |

