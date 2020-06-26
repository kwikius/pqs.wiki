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
| value  | type  | notes |
|---|---|---|
| Mn | integral_constant | |
| Md | integral_constant | |
| En | integral_constant |  |
| Ed | integral_constant |

| type name | type | notes |
|---|---|---|
| Mn | std::ratio<Mn,Md> | generalised multiplier |
| En   | pow10<En,Ed>   | generalised exponent |

## Type signature
| name |  type | notes |
|---|---|---|
| CFn   | conversion_factor<Mn, En> | |

| type_expression | result | notes |
|---|---|---|
| normalise\< CFin >  | CFout | Cfout is normalised conversion factor with same numeric value as CFin |


