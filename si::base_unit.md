 | [Home](https://github.com/kwikius/pqs/wiki) |
 [SI System](https://github.com/kwikius/pqs/wiki/SI-measurement-system)|
 [SI unit classes](https://github.com/kwikius/pqs/wiki/PQS-SI-system-units-classes)|

### Description
 
The [SI base units](https://en.wikipedia.org/wiki/SI_base_unit) in PQS are expressed as a subset of [normative units](https://github.com/kwikius/pqs/wiki/si::normative_unit), <a href="#note1" id="note1back"><sup>1</sup></a>.
Each SI base unit is associated with one of the [SI base quantities](https://en.wikipedia.org/wiki/International_System_of_Quantities#Base_quantities).

#### Signature
`si::base_unit<`[base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity)`>`

#### Headers
#include \<[pqs/systems/si/unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/unit.hpp)>

#### Individual headers <a href="#note2" id="note2back"><sup>2</sup></a>
* #include \<[pqs/systems/si/units/length_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/length_unit.hpp)>
* #include \<[pqs/systems/si/units/time_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/time_unit.hpp)>
* #include \<[pqs/systems/si/units/mass_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/mass_unit.hpp)>
* #include \<[pqs/systems/si/units/temperature_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/temperature_unit.hpp)>
* #include \<[pqs/systems/si/units/current_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/current_unit.hpp)>
* #include \<[pqs/systems/si/units/substance_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/substance_unit.hpp)>
* #include \<[pqs/systems/si/units/intensity_unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/units/intensity_unit.hpp)>

#### Notation

| typename | model of | notes |
|---|---|---|
|   Qb |  [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base-quantity) | |

| typename | type | notes |
|---|---|---|
| Ub | si::base_unit< Qb > |

#### Provides 

| concept | result |
|---|---|
| [unit](https://github.com/kwikius/pqs/wiki/concept-unit)\< Ub > | true|

| inline constant | result | 
|---|---|
| si::is_normative_unit\< Ub > | true |
| si::is_prefixable\< Ub > | false. By nature base units don't have prefixes  (the kg is a special case where kg is treated as the base unit symbol) |
| get_measurement_system\< Ub > | si_measurement_system|
| std::is_same_v< get_conversion_factor\<Ub>,conversion_factor<[std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)\<1>, <br>[exponent10](https://github.com/kwikius/pqs/wiki/type_template_exponent10)\<0> > | true | 


- <a id="note1" href="#note1back">[1]</a> A base_unit is a normative_unit and has a conversion factor of 1.
- <a id="note2" href="#note2back">[2]</a> As can be seen in the header files,The si base units are derived from base_unit type template rather than typedefs, which allows other dimensionality equivalent and conversion factor equivalent but separate units to use  base units for customisation



