 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
returns the dimension attribute of an entity.

### Notation

| type | model of | notes |
|---|---|---|
| Q  | unspecified | type with a [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) attribute | |
| A | [dimensionless_quantity](https://github.com/kwikius/pqs/wiki/concept-dimensionless_quantity) | |
| X | unspecified | type with no [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) attribute| |
| D | [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) | |

| type_function | result |  notes |
|---|---|---|
| get_dimension\< Q > | D | 
| get_dimension\< A > | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) | |
| get_dimension\< X >  | undefined | |