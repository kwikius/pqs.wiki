 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

## [Home](https://github.com/kwikius/pqs/wiki)

## type_template conversion_factor

## Description
A 'constexpr all the things' instantiable compile-time numeric constant represented as a rational number raised to a rational Base10 exponent. Maths is exact, but this means that it is possible for the number to overflow. Overflow will cause a compilation failure rather than a runtime failure.

### normal form
In normal form the rational number evaluates to a real number \<= 1 and  \< 10. The exponent may be any rational power of 10.

## Header 
[#include \<pqs/type_templates/conversion_factor.hpp>](https://github.com/kwikius/pqs/blob/master/src/include/pqs/type_templates/conversion_factor.hpp)

#Notation
| value pattern | type  | notes |
|---|---|---|
| mn[x] | integral_constant | |
| md[x] | integral_constant | |
| en[x] | integral_constant |  |
| ed[x] | integral_constant |

| typename pattern | type | notes |
|---|---|---|
| M[x] | std::ratio<mn[x],md[x]> | generalised multiplier |
| E[x] | pow10<en[x],ed[x]>   | generalised exponent |


| typename |  type | notes |
|---|---|---|
| CF   | conversion_factor<M, E> | |
| CFin   | conversion_factor<mnin, edin> | |
| CFout   | conversion_factor<mnout, edout> | std::ratio_less<Mout,std::ratio<10> > == true<br/>std::ratio_greater_equal<Mout,std::ratio<1> > == true |

| type_expression | result | notes |
|---|---|---|
| CF::multiplier | std::ratio\< Mn , Md> |
| CF::exponent   | std::ratio\< En , Ed > |
| normalise\< CFin >  | CFout | Cfout is normalised version of CFin |

| value | type |
|---|---|
| rI | integer type|
| rF  | floating point type |

| expression |requires | result |
|---|---|---|
| evaluate\< CF >() | CF can be evaluated to an integer without loss of precision | rI |
| evaluate\< CF >() | CF cannot be evaluated to an integer without loss of precision | rF |


