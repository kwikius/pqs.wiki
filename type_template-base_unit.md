 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Signature
``` base_unit<base_quantity Qb, measurement_system Sm> ``` 

#### Header
[#include <pqs/type_templates/base_unit.hpp>](https://github.com/kwikius/pqs/blob/master/src/include/pqs/type_templates/base_unit.hpp)

#### Description 
A model of [unit](https://github.com/kwikius/pqs/wiki/concept-unit) which combines <a href="#note1" id="note1back"><sup>1</sup></a> a [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity) and a  [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system)<br/>

#### Example
```c++
namespace pqs::imperial::length_unit{

   struct ft : base_unit<
      base_length,imperial_measurement_system
   >{};
}

int main()
{
   std::cout << pqs::imperial::length_unit::ft::name<pqs::charset_utf8> <<'\n';
}
sample output : ƒƫ
```
### Notation

| typename | model_of | notes |
|---|---|---|
| Qb  | [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity) | |
| Sm  | [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) | |
| Cs | CharSet | character encoding |
| Str  | basic_fixed_string |  |

| value | type | 
|---|---|
| str | Str|

|typename | type_template | notes |
|---|---|---|
| Ub | base_unit\< Qb , Sm > | |

#### Requires

| type expression | result |  notes |
|---|---|---|
| get_base_unit_symbol\< Qb, Sm, Cs> | str | a string representing the base_unit symbol for Ub in the CS encoding|


#### Provides

| concept |
|---|
| [unit](https://github.com/kwikius/pqs/wiki/concept-unit)\< Ub > |

| type expression | result | notes |
|---|---|---|
| Ub::name\< Cs > | str | string representing the base_unit symbol for Ub.<br/> name is initialised by get_base_unit_symbol\< Qb, Sm, Cs> |
 

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Base_unit_(measurement)





