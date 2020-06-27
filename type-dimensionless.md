 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions) |

## Description
A 'constexpr all the things' instantiable type for representing dimensionlessness in dimensional analysis expressions.<br/>
https://en.wikipedia.org/wiki/Dimensional_analysis#Dimensionless_concepts

## Header 

[#include \<pqs/types/dimensionless.hpp>](https://github.com/kwikius/pqs/blob/master/src/include/pqs/types/dimensionless.hpp)

## Notation

| value | type | notes |
|---|---|---|
| a     | dimensionless | constexpr |
| b     | dimensionless | constexpr |
| r     | dimensionless | constexpr |
| n     | integral_constant | |
| d     | integral constant | |

| type_function | result | |
|---|---|---|
| get_exponent<dimensionless> | std::ratio<0,1> | |


| function | result | notes |
|---|---|---|
| pqs::dimensionless x; | | constexpr constructor |
| pqs::dimensionless y = x; | | constexpr copy ctor |
| pqs::dimensionless z;<br/>  z= x; | | constexpr assignment|
| a * b | r |constexpr |
| a / b | r |constexpr |
| pow\<n>(a) | r |constexpr |
| pow\<n,d>(a) | r |constexpr |
| a == b | true | constexpr|
| a != b | false | constexpr|


