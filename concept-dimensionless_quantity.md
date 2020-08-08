 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
A type with a numeric value, existing in a dimensionless universe.<br/>
The c++ [inbuilt arithmetic types](https://en.cppreference.com/w/c/language/arithmetic_types) are models of dimensionless_quantity<a href="#note1" id="note1back"><sup>1</sup></a>.

### Notation

| type | model of | notes  |
|------|---------|--------|
| N   | dimensionless_quantity | |

| value | type  | notes |
|-------|-------|-------|
| n1, n2    | N     |  |
| nres  | N     | local result  |
| b | bool |  local result |

#### Provides
| concept | notes
| --- | --- |
| [scalar](https://github.com/kwikius/pqs/wiki/concept-scalar)\< _**N**_ >  | |

| typefunction | result | notes |
|---|---|---|
| get_dimension\< N > | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) | |

#### Requires 
| inline_bool_constant | value| notes |
|---|---|---|
| impl::is_dimensionless_quantity_impl\< N > | true| states that N meets the requirements below |

| typestruct | result | notes |
|---|---|---|
| impl::get_dimension_impl\< N > | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) | |

| function  | result | notes
|---|---|---|
| n1 × n2 | nres | |
| n1 / n2 | nres | |
| n1 + n2 | nres | |
| n1 - n2 | nres | |
| n1 < n2 | b | |
| n1 <= n2 | b | |
| n1 != n2 | b | |
| n1 == n2 | b | |
| n1 >= n2 | b | |
| n1 > n2 | b | |

#### Notes
<a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Dimensionless_quantity
