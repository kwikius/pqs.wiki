 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions) |

## type_template conversion_factor

### Header 
[#include \<pqs/type_templates/conversion_factor.hpp>](https://github.com/kwikius/pqs/blob/master/src/include/pqs/type_templates/conversion_factor.hpp)

## Description
A 'constexpr all the things' instantiable compile-time numeric constant.<br/> 
The number is represented as a rational number n raised to a rational base10 exponent e.<br/>
let v be the conversion factors value.  
`v =  n * 10 ^ e `

conversion factors can be easily composed from other conversion factors using runtime (constexpr) math operations on them and their exponents and multipliers.

Maths is exact, but this means that it is possible for the number to overflow. Overflow will cause a compilation failure rather than a runtime failure.

The exponent may be any rational power of 10.

### normal form
In normal form the multiplier of the conversion factor evaluates to a number n , where n \<= 1 and n \< 10. The exponent is adjusted accordingly.

### Notation
| value pattern | type  | notes |
|---|---|---|
| mn[x] | [std::intmax_t](https://en.cppreference.com/w/cpp/types/integer) | |
| md[x] | [std::intmax_t](https://en.cppreference.com/w/cpp/types/integer) | |
| en[x] | [std::intmax_t](https://en.cppreference.com/w/cpp/types/integer) |  |
| ed[x] | [std::intmax_t](https://en.cppreference.com/w/cpp/types/integer) |

| typename pattern | type | notes |
|---|---|---|
| M[x] | [std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)<mn[x],md[x]> | multiplier pattern|
| E[x] | power10<en[x],ed[x]>   | exponent pattern |
| CF[x] | conversion_factor<M[x],E[x]> > |  conversion factor pattern |


| typename |  type | notes |
|---|---|---|
| CF   | conversion_factor<M, E> | |
| CFi   | conversion_factor<Mi, Ei> | |
| CFo   | conversion_factor<Mo, Eo> | [std::ratio_less](https://en.cppreference.com/w/cpp/numeric/ratio/ratio_less)\<Mo,[std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)<10> > == true<br/>[std::ratio_greater_equal](https://en.cppreference.com/w/cpp/numeric/ratio/ratio_greater_equal)\<Mo,[std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)<1> > == true |

| type_expression | result | notes |
|---|---|---|
| CF::multiplier | [std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)\< mn , md> |
| CF::exponent   | exponent10\< en , ed > |
| normalise\< CFi >  | CFo | Cfo is the [normalised version of CFi](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor#normal-form) |

| value | type | notes |
|---|---|---|
| i | integer type| |
| f  | floating point type | |
| cf | conversion_factor | |
| cfr | conversion_factor | local result|
| r | std::ratio | |
| e10 | pqs::exponent10 |  |

| expression | result | requires | notes |
|---|---|---|---|
| r * cf |  cfr |  | the multiplier of cf is multiplied by r |
| cf * r |   cfr |  | the multiplier of cf is multiplied by r |
| cf / r |  cfr  |  | the multiplier of cf is multiplied by r |
| r / cf |  cfr  |  | multiplier of cfr is r / multiplier of cf,<br/> exponent is negation of expont in cf|
| r * e10  |   cfr |  | the multiplier of cfr is r and the exponent is e10 |
| e10 * r  |   cfr |  | the multiplier of cfr is r and the exponent is e10 |
| r / e10  |   cfr |  | the multiplier of cfr is r and the exponent is e10 |
| e10 / r  |   cfr |  | the multiplier of cfr is 1/r and the exponent is e10 |
| cf * e10  |   cfr |  |  exponent of cf in cfr is raised by e10 |
| e10  * cf |   cfr |  |  exponent of cf in cfr is raised by e10 |
| cf / e10  |   cfr |  |  exponent of cf in cfr is raised by e10 |
| e10  / cf |   cfr |  |  cfx --> 1/cf and then raised by e10 |
| evaluate\< CF >() | i | CF can be evaluated to an integer<br/> without loss of precision |  |
| evaluate\< CF >() | f | CF cannot be evaluated to an integer<br/> without loss of precision | |


