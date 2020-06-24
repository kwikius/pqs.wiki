## Description
a base_quantity raised to some rational power

## Notation

| type | model of | notes |
|---|---|---|
| E | base_quantity_exponent | |
| E1, E2 | base_quantity_exponent | | 
| B | base_quantity | |
| R | rational | |


## Requires

|static_constant | value | notes |
|---|---|---|
| is_base_quantity_exponent\<E> | true | |

| type_expression | result | notes |
|---|---|---|
| get_base_quantity\<E> | B | B is the base_quantity for E |
| get_exponent\<E>     | R | R is the exponent of E |

## Provides
|static_constant | value | notes |
|---|---|---|
| of_same_base_quantity\<E1,E2> | true if E1,E2 have same base quantity else false | |