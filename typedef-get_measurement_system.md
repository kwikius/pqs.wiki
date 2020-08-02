 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
Return the [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) of an entity

#### Header
[#include pqs/concepts/associated/get_measurement_system.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/concepts/associated/get_measurement_system.hpp)

### Notation

| typename | model of | notes |
|---|---|---|
| Sm |  [measurement_system](https://github.com/kwikius/pqs/wiki/concept-measurement_system) | |
| T | unspecified | |

#### Provides
| typedef | result | notes |
|---|---|---|
| get_measurement_system\< T > | Sm | std::remove_cvref_t is applied to T  |

#### Requires
|typefunction | result| notes |
|---|---|---|
| impl::get_measurement_system_impl\< T > | Sm | custom implementation |
