 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

## concept base_unit

### Description 
A unit whose [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) represents a [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity) of the unit's [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system)<br/>
https://en.wikipedia.org/wiki/Base_unit_(measurement)

## Notation

| type | model of | notes |
|---|---|---|
| T | base_unit | |

## Requires

| concept | notes |
|---|---|
|  [unit](https://github.com/kwikius/pqs/wiki/concept-unit)\< T > | |

| static_constant | value | notes|
|---|---|---|
| is_base_unit\< T > | true | Must be explicitly specialised for T to be a model. structural conformance is not sufficient|

## Implies

| expression| value | notes|
|---|---|--|
| [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity)\<get_dimension\< T > > | true | |
| using c = get_conversion_factor\< T >;<br/> c::exponent::type{} == ratio<0>{};<br/> c::multiplier{} == ratio<1>{}; |<br/>true<br/>true | |



