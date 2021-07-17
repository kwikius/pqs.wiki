### Description
 
The [SI base units](https://en.wikipedia.org/wiki/SI_base_unit) are represented in PQS as a subset of [normative units](https://github.com/kwikius/pqs/wiki/si::normative_unit), <a href="#note1" id="note1back"><sup>1</sup></a> where each SI base unit is associated with a [base quantity](https://en.wikipedia.org/wiki/International_System_of_Quantities#Base_quantities). The base unit ties the quantity to some physical measurement of the base quantity giving meaning to the numeric value expressed in the base unit as representing a defined measure of the quantity.

#### Signature
`si::base_unit<`[base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity)`Qb>`

#### Header
#include \<[pqs/systems/si/unit.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/unit.hpp)>

#### Notation

| typename | model of | notes |
|---|---|---|
|   Qb |  [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base-quantity) | |

| typename | type | notes |
|---|---|---|
| Ub | si::base_unit< Qb > |
| C | conversion_factor<[std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)\<1>, [exponent10](https://github.com/kwikius/pqs/wiki/type_template_exponent10)\<0> > |

#### Provides 

| concept | result |
|---|---|
| [unit](https://github.com/kwikius/pqs/wiki/concept-unit)\< Ub > | true|

| inline constant | result | 
|---|---|
| si::is_normative_unit\< Ub > | true |
| si::is_prefixable\< Ub > | false. By nature base units don't have prefixes  (the kg is a special case) |
| get_measurement_system\< Ub > | si_measurement_system|
| std::is_same< get_conversion_factor<Ub>,C> | true | 


- <a id="note1" href="#note1back">[1]</a> A base_unit is a normative_unit and has a conversion factor of 1.




