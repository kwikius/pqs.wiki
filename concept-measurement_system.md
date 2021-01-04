 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
Applies semantic rules <a href="#note1" id="note1back"><sup>1</sup></a> to a [measurement_universe](https://github.com/kwikius/pqs/wiki/concept-measurement_universe) 



### Notation

| type | model of | notes |
|---|---|---|
| Sm | measurement_system |
| qB | base_unit in set of base units for Sm| 
| Cs | character_encoding | 

#### Requires

| concept | notes |
|---|---|
| [identity_meta_function](https://github.com/kwikius/pqs/wiki/concept-identity_meta_function)\< Sm > | |

|inline_string_constant | value | notes |
|---|---|---|
| get_base_unit_symbol\< Qb, Sm, Cs > | the string for the baseunit Qb in the encoding specified by Charset | Required for all base_units of Sm |

#### Notes
<a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/System_of_measurement