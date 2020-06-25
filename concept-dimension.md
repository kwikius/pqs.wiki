 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

## Description 
'constexpr all the things' instantiable signature of an abstract physical quantity with dimensional algebra operations

https://en.wikipedia.org/wiki/Dimensional_analysis<br/>
https://en.wikipedia.org/wiki/Quantity_calculus

## Notation
| type | model of | notes |
|---|---|---|
| D | dimension | |
| D1 | dimension | |
| D2 | dimension | |
| Dres | dimension | |

| value | type | notes |
|---|---|---|
| d | D | |
| d1 | D1 | |
| d2 | D2 | |
| dres | D | local result |

## Provides

| expression | requires | result type | notes |
|---|---|---|---|
| d1 * d2  |  d1 != dimensionless{} / d2 | dres | |
| d1 * d2  |  d1 == dimensionless{} / d2 | dimensionless | |
| d1 / d2  |  d1 !=  d2 | dres | |
| d1 / d2  |  d1 ==  d2 | dimensionless | |
| d * dimensionless{}  |  | d | |
| d / dimensionless{}  |  | d | |
| dimensionless{} * d   |  | d | |
| dimensionless{} / d   |  | dres | dres is inverse dimension of d |

