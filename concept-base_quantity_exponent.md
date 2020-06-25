## Description
a base_quantity raised to some rational power

## Notation

| type | model of | notes |
|---|---|---|
| E | base_quantity_exponent | |
| E1, E2, E3, E4, E5 , E6, E7| base_quantity_exponent | | 
| B | base_quantity | |
| R | rational | |
| D | dimension |

| value | type | notes |
|---|---|---|
| e1 | E1 | |
| e2 | E2 | |
| e3 | E3 | |

## Requires

|static_constant | value | notes |
|---|---|---|
| is_base_quantity_exponent\<E> | true | |

| type_expression | result | notes |
|---|---|---|
| get_base_quantity\<E> | B | B is the base_quantity for E |
| get_exponent\<E>     | R | R is the exponent of E |

## Provides

| concept | notes |
|---|---|
| dimension\<E> | a base_quantity_exponent is implicitly a model of dimension |

|static_constant | value | notes |
|---|---|---|
| of_same_base_quantity\< E1, E2 > | true if E1,E2 have same base quantity else false | |

| type_expression |requires | result | notes |
|---|---|---| --- | 
| binary_op\< E1, times, E2 > | of_same_base_quantity\<E1,E2> == true  )|(get_exponent\<E1>{} + get_exponent\<E2>{} == ratio\<0>{}) ? dimensionless :  E3 | adds the exponents of E1 and E2 |

| binary_op\< E1, divides, E2 > | of_same_base_quantity\<E1,E2> == true && (get_exponent\<E1>{} - get_exponent\<E2>{} != ratio\<0>{} )| E4 | subtracts the exponents of E1 and E2 |
| binary_op\< E, to_power, R > | R{} != ratio\<0>{}  | E5 | multiplies the exponent of E by R |

| expression | result | notes |
|---|---|---|
| 