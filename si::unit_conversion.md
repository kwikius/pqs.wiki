 | [Home](https://github.com/kwikius/pqs/wiki) |
 [SI System](https://github.com/kwikius/pqs/wiki/SI-measurement-system)|
 [SI unit classes](https://github.com/kwikius/pqs/wiki/PQS-SI-system-units-classes)|

#### Description
This class consists of represenattions of units from other measurements systems in the si measurement system. The conversion_factor of the unit_conversion provides a scaling of the numeric value of the external unit to the numeric value in a coherent SI unit of the same dimension. The SI system considers these units second class citizens and does not recommend their use in calculations.

#### Signature
`si::unit_conversion<`[dimension](https://github.com/kwikius/pqs/wiki/concept-dimension)`,`[conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor)`>`

#### Header
#include \<[pqs/systems/si/unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/unit.hpp)> 

#### Notation

| typename | model of | notes |
|---|---|---|
|   D |  [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) | |


| typename | type | notes |
|---|---|---|
| CF  | [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor) |
| UC | si::unit_conversion< D, CF > |

#### Provides 

| concept | result |
|---|---|
| [unit](https://github.com/kwikius/pqs/wiki/concept-unit)\< UC > | true|

| inline constant | result | 
|---|---|
| si::is_normative_unit\< UC > | false |
| get_measurement_system\< UC > | si_measurement_system|
