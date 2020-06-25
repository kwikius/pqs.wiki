[Home](https://github.com/kwikius/pqs/wiki)

## concept base_unit

### Description 
A unit representing a [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity)<br/>
https://en.wikipedia.org/wiki/Base_unit_(measurement)

## Notation

| type | model of | notes |
|---|---|---|
| T | base_unit | |

## Requires

| concept | notes |
|---|---|
|  [unit](https://github.com/kwikius/pqs/wiki/concept-unit)\< T > | |

| axiom | notes|
|---|---|
| base_quantity\<get_dimension\< T > > |  |
| using c = get_conversion_factor\< T >;<br/> static_assert(c{}() == 1); | |



| static_constant | value | notes|
|---|---|---|
| is_base_unit\< T > | true | Must be explicitly set to be a model. structural conformance is not sufficient|



