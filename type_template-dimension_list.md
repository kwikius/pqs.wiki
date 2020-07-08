 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Signature
``` pqs::dimension_list<base_quantity_exponent...>```

#### Header file
[#include \<pqs/type_templates/dimension_list.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/type_templates/dimension_list.hpp)

#### Description
A list of [base_quantity_exponents](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent).

#### Notes
A single element dimension_list is replaced by its element.<br/>
A zero element dimension_list is replaced by [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless).

### Notation

| typename | type | notes |
|---|---|---|
| dlist | dimension_list\< [base_quantity_exponent...](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent)> | |

| typename | model of | notes |
|---|---|---|
| Eb       | [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent)> | |

| value | type | notes |
|---|---|---|
| d  | dlist | |
| d1  | dlist | |
| d2  | dlist | |
| dr  | dlist | local result |
| e   | Eb | |

#### Provides

| concept | notes |
|---|---|
| [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension)\< dlist > | |

| expression | result | requires | notes |
|---|---|---|---|
| d1 * d2 | dr       | d1 != dimensionless/d2 | |
| d1 * d2 | dimensionless | d1 == dimensionless/d2 | |
| d1 / d2 | dr        | d1 != d2 | |
| d1 / d2 | dimensionless        | d1 == d2 | |
| e * d   | dr  |  | |
| d * e   |  dr | | |
| d / e   |  dr | | |
| e / d    |  dr | | |
| d * dimensionless | d | | |
| dimensionless * d | d | | |
| d / dimensionless | d | | |
| dimensionless / d | dr | | inverse of d |


