 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
A measurable quantity <a href="#note1" id="note1back"><sup>1</sup></a> with a [unit](https://github.com/kwikius/pqs/wiki/concept-unit) and a numeric_value <a href="#note2" id="note2back"><sup>2</sup></a>.

#### Relation of numeric_value and conversion factor
 - [See example](https://github.com/kwikius/pqs/wiki/concept-quantity#relation-of-numeric-value-of-quantities-of-same-dimension)

### Notation
| type  | model of          | notes |
|------|-------------------| ---- | 
| Q, Qj, Qk, Qr    | quantity | |
| U    | [unit](https://github.com/kwikius/pqs/wiki/concept-unit)              | |
| V, Vr    | [dimensionless_quantity](https://github.com/kwikius/pqs/wiki/concept-dimensionless_quantity)  |    |
| Sm |  [measurement_system](https://github.com/kwikius/pqs/wiki/type_function-get_measurement_system) | |
| D | [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension) | |
| Ds | [simple_dimension](https://github.com/kwikius/pqs/wiki/concept-simple_dimension) | |


| value | type | notes 
|---- | ---- | --- |
| q | Q | |
| qJ | Qj | |
| qK | Qk | |
| qR | Qr | local result|
| vR | Vr | local result |
| v | V  | The numeric value of **_q_** |
| N, D | int|  |
| b | bool | |

| type_alias | type | notes |
|---|---|---|
| C | [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor)\< N , D > | |

#### Provides

| concept | notes
| --- | --- |
| [scalar](https://github.com/kwikius/pqs/wiki/concept-scalar)\< Q >  | |
| quantity\< Q >  | |

| operation | result | requires| notes |
|---|---|---|---|
| qJ + qK | qR | DA and provide_operator\< Qj, plus, Qk> == true | To disable, set impl::provide_operator_plus_impl<Qj,Qk> false|
| qJ - qK | qR | DA and provide_operator\< Qj ,minus, Qk> == true |To disable, set impl::provide_operator_minus_impl<Qj,Qk> false |
| qJ * qK | qR| DA and provide_operator\< Qj, times, Qk> == true| To disable, set impl::provide_operator_times_impl<Qj,Qk> false|
| qJ * qK | vR| DA and provide_operator\< Qj, times, Qk> == true | To disable, set impl::provide_operator_times_impl<Qj,Qk> false|
| qJ / qK | qR| DA and provide_operator\< Qj, divides, Qk> == true | To disable, set impl::provide_operator_divides_impl<Qj,Qk> false|
| qJ / qK | vR| DA and provide_operator\< Qj, divides, Qk> == true | To disable, set impl::provide_operator_divides_impl<Qj,Qk> false|
| pow\<N>(q) | qR | DA and provide_operator\< Qj, pow, std::ratio<N,1> > == true |To disable, set impl::provide_operator_pow_impl<Qj,N,1> false |
| pow\<N,D>(q) | qR | DA and provide_operator\< Qj, pow, std::ratio<N,D> > ==true|To disable, set impl::provide_operator_pow_impl<Qj,N,D> false |
| qJ < qK | b | DA and provide_operator_cmp\< Qj, Qk > == true | To disable, set impl::provide_operator_cmp_impl<Qj,Qk> false  |
| qJ <= qK | b | DA and provide_operator_cmp\< Qj, Qk > == true |To disable, set impl::provide_operator_cmp_impl<Qj,Qk> false  |
| qJ != qK | b | DA and provide_operator_cmp\< Qj, Qk > == true | To disable, set impl::provide_operator_cmp_impl<Qj,Qk> false |
| qJ == qK | b | DA and provide_operator_cmp\< Qj, Qk > == true | To disable, set impl::provide_operator_cmp_impl<Qj,Qk> false |
| qJ >= qK | b | DA and provide_operator_cmp\< Qj, Qk > == true | To disable, set impl::provide_operator_cmp_impl<Qj,Qk> false |
| qJ > qK | b | DA and provide_operator_cmp\< Qj, Qk > == true |  To disable, set impl::provide_operator_cmp_impl<Qj,Qk> false |

| alias_template | result | notes | 
|---|---|---| 
| [get_measurement_system](https://github.com/kwikius/pqs/wiki/typefunction-get_measurement_system)\< Q > | Sm | The measurement_system of U |
| [get_dimension](https://github.com/kwikius/pqs/wiki/type_function-get_dimension)\< Q >  |  D | the dimension of U |
| [get_conversion_factor](https://github.com/kwikius/pqs/wiki/type_function-get_conversion_factor)\< Q > | C | the conversion factor for U |
| [get_simple_dimension](https://github.com/kwikius/pqs/wiki/type_function-get_simple_dimension)\< Q >  |  Ds | the simple_dimension of U |
|  [get_unit](https://github.com/kwikius/pqs/wiki/type_function-get_unit)\< Q >    | _U_      |  |
|  [get_numeric_type](https://github.com/kwikius/pqs/wiki/type_function-get_numeric_type)\< Q > | _V_ |  |

| inline_bool_constant  |  value | notes |
| --- | --- | --- |
| dimensionally_equivalent\< Qj, Qk > |  true if Qj and Qk are dimensionally<br/> equivalent else false |  applies std::remove_cvref_t <br/>to Qj,Qk before testing |
| same_measurement_system\< Qj, Qk > | true if units of Qj and Qk are <br/> in same measurement system<br/> else false  |  applies std::remove_cvref_t<br/> to Qj,Qk before testing |

#### Requires: 

| inline_bool_constant  |  value | notes |
| --- | --- | --- | 
| impl::is_quantity_impl< Q > | true | states that Q <br/> fulfills the requirements below|

| [typestruct](https://github.com/kwikius/pqs/wiki/concept-typestruct) | result | notes | 
|----------------| --------|  --- | 
|  impl::get_unit_impl\< Q >    | _U_      |  |
|  impl::get_numeric_type_impl\< Q > | _V_ |  |

| function | result | notes |
| ---------| --------| -----------|
| get_numeric_value( q ) | v |  |



#### Relation of numeric value of quantities of same dimension\:
For a model of quantity q, the [conversion_factor](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor) is the factor by which to multiply the numeric_value of q, to convert q to a dimensionally_equivalent quantity in the same measurement system, with a  conversion_factor that evaluates to 1.<br/>
Let Qb be a model of quantity where `evaluate<get_conversion_factor< Qb > >() == 1`.<br/>
Let Q be a dimensionally_equivalent model of quantity in same measurement_system as Qb , where `evaluate<get_conversion_factor<Q> >() != 1`.<br/>


```c++
   using namespace pqs;

   using Qb = si::length::m<>;
   using Q  = si::length::ft<>;

   static_assert( same_measurement_system< Q,Qb > );
   static_assert( evaluate<get_conversion_factor< Qb > >() == 1 );
   static_assert( evaluate<get_conversion_factor< Q > >() != 1 );

   constexpr dimensionless_quantity n = -12345.678;
   
   constexpr Q  q{n};
   constexpr Qb qB = q;

   static_assert( 
      get_numeric_value(qB) == 
         get_numeric_value(q) * evaluate<get_conversion_factor<Q> >() 
   );
```
#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Physical_quantity
- <a id="note2" href="#note2back">[2]</a>  https://en.wikipedia.org/wiki/Number.


