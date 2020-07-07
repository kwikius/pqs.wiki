 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

## concept unit

## Description
consists of a measurement_system, a dimension and a conversion_factor.<br/>

## numeric relationship of conversion factor in a Unit

Let U be a unit 
if k is the numerical value of the U's conversion factor.
let Ub be a base_unit of the same dimension 

## reference
https://en.wikipedia.org/wiki/Unit_of_measurement<br/>
https://en.wikipedia.org/wiki/International_System_of_Units

## Notation

| type | model of | notes |
|---|---|---|
| U | unit | |
| S | [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) | |
| D | [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) | |
| C | [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor)

## Requires 

|type_function | returns | notes |
|---|---|---|
| [get_measurement_system](https://github.com/kwikius/pqs/wiki/type_function-get_measurement_system)\< U > | S  | the measurement system for U  |
| [get_dimension](https://github.com/kwikius/pqs/wiki/type_function-get_dimension)\< U >  |  D | the dimension of U |
| [get_conversion_factor](https://github.com/kwikius/pqs/wiki/type_function-get_conversion_factor)\< U > | C | the conversion factor for U |