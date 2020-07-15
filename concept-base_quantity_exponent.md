 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
a [base_quantity](https://github.com/kwikius/pqs/wiki/concept-base_quantity) raised to a non-zero rational power

### Notation

| type | model of | notes |
|---|---|---|
| E | base_quantity_exponent | |
| E1, E2| base_quantity_exponent | | 
| Eres | base_quantity exponent | local result |
| B | base_quantity | |
| R | rational | |
| D | [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) |

| value | type | notes |
|---|---|---|
| e1 | E1 | |
| e2 | E2 | |
| eres | Eres | |
| n  | int | |
| d  | int | |

#### Requires

|inline_constant | value | notes |
|---|---|---|
| is_base_quantity_exponent\<E> | true | Customise for a valid model of base_quantity_exponent |

| type_expression | result | notes |
|---|---|---|
| get_base_quantity\<E> | B | B is the base_quantity for E |
| get_exponent\<E>     | R | R is the exponent of E. R is never equal to ratio<0>{} |
| make_base_quantity_exp<B,R> | E | construct a base_quantity_exponent |

#### Provides

| concept | notes |
|---|---|
| [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension)\<E> | a model of base_quantity_exponent is implicitly a model of dimension |

|static_constant | value | notes |
|---|---|---|
| of_same_base_quantity\< E1, E2 > | true if E1,E2 are exponents of same base quantity | |

| expression |requires | result | notes |
|---|---|---| --- | 
|e1 * e2 | of_same_base_quantity\<E1,E2> | let ra = get_exponent\<E1>{};<br/>let rb = get_exponent\<E2>{};<br/> ((ra + rb) == ratio\<0>{})<br/> ? dimensionless<br/> :  eres | adds the exponents of e1 and e2 |
|e1 * e2 | not of_same_base_quantity\<E1,E2> | sort(dimension_list<E1,E2>{}) | sort using total ordering of base_quantities |
|e1 / e2| of_same_base_quantity\<E1,E2> | let ra = get_exponent\<E1>\{};<br/> let rb = get_exponent\<E2>{};<br/> ((ra - rb) == ratio\<0>{})<br/> ? dimensionless<br/> : eres | subtracts the exponents of e1 and e2 |
|e1 / e2 | not of_same_base_quantity\<E1,E2> | let e2_inv = dimensionless{}/e2; <br/> sort(dimension_list<E1,decltype(e2_inv)>{}) | sort using total ordering of base_quantities |
| pow<n,d>(e) |  | let r = get_exponent\<E>{};<br/> ((r * ratio<n,d>{}) == ratio\<0>{})<br/>? dimensionless <br/> : eres | multiplies the exponent of e by ratio<n,d>{} |
