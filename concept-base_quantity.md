## Description
A phenomena considered fundamental within a measurement_universe.

## Notation

| type | model of | notes |
| -----|---------|-------|
| T    | base_quantity |
| qA   | base_quantity | |
| qB   | base_quantity | |

| value | type | notes |
|-------|------|-------|
| a     | qA | |
| b     | qB  |  |
| r1     | bool | |
| r2     | bool | |



| type_expression | result | notes |
|-------|------|-------|
| T::type | T  | |
| binary_op<qA,less,qB> | boolean_constant | to meet the requirments of meta::totally_ordered | 
| binary_op<qA,equal_to,qB> | boolean_constant | to meet the requirments of meta::totally_ordered  |

<!--
| expression | result | notes |
|------------|--------|---|
| a < b      |   r1    |
| a == b      |   r2    |
-->





