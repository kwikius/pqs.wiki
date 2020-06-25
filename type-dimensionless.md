## Description
An instantiable type for representing dimensionlessness in dimensional analysis expressions.<br/>
https://en.wikipedia.org/wiki/Dimensional_analysis#Dimensionless_concepts

## Header 

https://github.com/kwikius/pqs/blob/master/src/include/pqs/types/dimensionless.hpp

## Notation

| value | type | notes |
|---|---|---|
| a     | dimensionless | |
| b     | dimensionless | |
| r     | dimensionless | |
| n     | integral_constant | |
| d     | integral constant | |

| type_function | result | |
|---|---|---|
| get_exponent<dimensionless> | std::ratio<0,1> | |


| function | result | notes |
|---|---|---|
| pqs::dimensionless x; | | constructor |
| pqs::dimensionless y = x; | | copy ctor |
| pqs::dimensionless z;<br/>  z= x; | | assignment|
| a * b | r | |
| a / b | r | |
| pow\<n>(a) | r | |
| pow\<n,d>(a) | r | |
| a == b | true | |
| a != b | false | |


