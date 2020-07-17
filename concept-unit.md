 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
Consists of a [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system),
a  [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension)
and a [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor).<br/>

### Reference
https://en.wikipedia.org/wiki/Unit_of_measurement<br/>
https://en.wikipedia.org/wiki/International_System_of_Units

### Notation

| type | model of | notes |
|---|---|---|
| U | unit | |
| S | [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) | |
| D | [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) | |
| Ds | [simple_dimension](https://github.com/kwikius/pqs/wiki/concept-simple_dimension) | |
| C | [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor)

#### Requires 

| inline_constant | type | value |
|---|---|---|
| is_unit\< U > | bool | true |

|type_function | returns | notes |
|---|---|---|
| [get_measurement_system](https://github.com/kwikius/pqs/wiki/type_function-get_measurement_system)\< U > | S  | the measurement system for U  |
| [get_dimension](https://github.com/kwikius/pqs/wiki/type_function-get_dimension)\< U >  |  D | the dimension of U |
| [get_conversion_factor](https://github.com/kwikius/pqs/wiki/type_function-get_conversion_factor)\< U > | C | the conversion factor for U |

#### Provides

| concept | notes |
|---|---|
| unit\< U > | |

|type_function | returns | notes |
|---|---|---|
|get_simple_dimension\< U > | Ds | |
