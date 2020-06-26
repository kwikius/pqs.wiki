 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

## type_template conversion_factor

### Header 
[#include \<pqs/type_templates/conversion_factor.hpp>](https://github.com/kwikius/pqs/blob/master/src/include/pqs/type_templates/conversion_factor.hpp)

## Description
A 'constexpr all the things' instantiable compile-time numeric constant.<br/> 
The number is represented as a rational number n raised to a rational Base10 exponent e.<br/>
let v be the conversion factors value.  
`v =  n * 10 ^ e `

Maths is exact, but this means that it is possible for the number to overflow. Overflow will cause a compilation failure rather than a runtime failure.

The exponent may be any rational power of 10.

### normal form
In normal form the multiplier of the conversion factor evaluates to a number n , where n \<= 1 and n \< 10. The exponent is adjusted accordingly.

### Notation
| value pattern | type  | notes |
|---|---|---|
| mn[x] | integral_constant | |
| md[x] | integral_constant | |
| en[x] | integral_constant |  |
| ed[x] | integral_constant |

| typename pattern | type | notes |
|---|---|---|
| M[x] | [std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)<mn[x],md[x]> | multiplier pattern|
| E[x] | cf_10_to_power<en[x],ed[x]>   | exponent pattern |
| CF[x] | conversion_factor<M[x],E[x]> > |  conversion factor pattern |


| typename |  type | notes |
|---|---|---|
| CF   | conversion_factor<M, E> | |
| CFi   | conversion_factor<Mi, Ei> | |
| CFo   | conversion_factor<Mo, Eo> | [std::ratio_less](https://en.cppreference.com/w/cpp/numeric/ratio/ratio_less)\<Mo,[std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)<10> > == true<br/>[std::ratio_greater_equal](https://en.cppreference.com/w/cpp/numeric/ratio/ratio_greater_equal)\<Mo,[std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)<1> > == true |

| type_expression | result | notes |
|---|---|---|
| CF::multiplier | [std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)\< mn , md> |
| CF::exponent   | [std::ratio](https://en.cppreference.com/w/cpp/numeric/ratio/ratio)\< en , ed > |
| normalise\< CFi >  | CFo | Cfo is the [normalised version of CFi](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor#normal-form) |

| value | type |
|---|---|
| ri | integer type|
| rf  | floating point type |

| expression |requires | result |
|---|---|---|
| evaluate\< CF >() | CF can be evaluated to an integer without loss of precision | ri |
| evaluate\< CF >() | CF cannot be evaluated to an integer without loss of precision | rf |


