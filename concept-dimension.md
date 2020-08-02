  | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description 
Instantiable signature of an abstract physical quantity with dimensional algebra <a href="#note1" id="note1back"><sup>1</sup></a>
<a href="#note2" id="note1back"><sup>2</sup></a> operations.

A dimension is a [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) , 
a [dimension_list](https://github.com/kwikius/pqs/wiki/type_template-dimension_list) or a 
[custom_dimension](https://github.com/kwikius/pqs/wiki/concept-custom_dimension).

### Notation
| type | model of | notes |
|---|---|---|
| D | dimension | |
| D1 | dimension | |
| D2 | dimension | |
| Dres | dimension | |
| Ds | simple_dimension | |

| value | type | notes |
|---|---|---|
| d | D | |
| d1 | D1 | |
| d2 | D2 | |
| dres | Dres | local result |
| num | int| |
| den | int | |

#### Provides

| concept | notes |
|---|---|
| dimension\< D > | |

| typedef |  result | notes |
|---|---|---|
| get_simple_dimension\<D > | Ds | |

| expression | requires | result type | notes |
|---|---|---|---|
| d1 * d2  |  d1 != [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless)() / d2 | dres | constexpr |
| d1 * d2  |  d1 == [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless)() / d2 | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) |  constexpr|
| d1 / d2  |  d1 !=  d2 | dres | constexpr |
| d1 / d2  |  d1 ==  d2 | [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless) | constexpr |
| d * [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless)()  |  | d | constexpr|
| d / [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless)()  |  | d | constexpr |
| [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless)() * d   |  | d | constexpr |
| [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless)() / d   |  | dres | dres is inverse dimension of d, constexpr |
| pow\<num>(d) |  | multiplies the base_quantity_exponents of d by ratio\<num>() |
| pow\<num,den>(d) | | multiplies the base_quantity_exponents of d by ratio\<num,den>() |


#### Requires 

| inline_bool_constant |  value | notes |
|---|---|---|
| impl::is_dimension_impl\< D > |  true | states that D fulfills the requirements below |

| typefunction |  result | notes |
|---|---|---|
| impl::get_simple_dimension_impl\<D > | Ds | |

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Dimensional_analysis
- <a id="note2" href="#note1back">[2]</a> https://en.wikipedia.org/wiki/Quantity_calculus
