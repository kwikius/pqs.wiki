 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
A unit <a href="#note1" id="note1back"><sup>1</sup></a> consists of a [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system),
a  [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension)
and a [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor).<br/>

### Notation

| type | model of | notes |
|---|---|---|
| U, U1, U2 | unit | |
| Sm | [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) | |
| D | [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) | |
| Ds | [simple_dimension](https://github.com/kwikius/pqs/wiki/concept-simple_dimension) | |
| C | [conversion_factor\<...>](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor) |

### Notation

| value | type | notes |
|---|---|---|
| u   | U |   |
| u1 | U1  |    |
| u2 | U2  |    |
| n  | rational number |  |
| b | bool |  |


#### Provides
| concept | notes |
|---|---|
| unit\< U > | |

| operation | result | requires |  notes |
|---|---|---|---|
| u1 * u2 | u | same_measurement_system(u1 , u2) | |
| u1 / u2  | u | same_measurement_system(u1 , u2) | |
| u1 ^ n   | u |  | |
| u1 == u2 | b | | |
| u1 != u2 | b | | |

|alias_template | returns |
|---|---|
|get_simple_dimension\< U > | Ds | 
|get_measurement_system\< U > | Sm | 
|get_dimension\< U > | D |
|get_conversion_factor\< U > | C | 

#### Requires 

| inline_bool_constant |  value | notes|
|---|---|---|
| impl::is_unit_impl\< U > | true | Implies that U meets the requirements below|

|[typestruct](https://github.com/kwikius/pqs/wiki/concept-typestruct) | returns | notes |
|---|---|---|
| [impl::get_measurement_system_impl](https://github.com/kwikius/pqs/wiki/type_function-get_measurement_system)\< U > | Sm  | the measurement system for U  |
| [impl::get_dimension_impl](https://github.com/kwikius/pqs/wiki/type_function-get_dimension)\< U >  |  D | the dimension of U |
| [impl::get_conversion_factor_impl](https://github.com/kwikius/pqs/wiki/type_function-get_conversion_factor)\< U > | C | the conversion factor for U |

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Unit_of_measurement<br/>
