[Home](https://github.com/kwikius/pqs/wiki)

## concept base_unit

### Description 
A unit whose dimension represents a [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity) of the unit's [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) and whose [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor) is 1<br/>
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
| is_base_unit\< T > | true | Must be explicitly specialised for T to be a model. structural conformance is not sufficient|



