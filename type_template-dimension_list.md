 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Signature
``` pqs::dimension_list<base_quantity_exponent...>```

#### Header file
[#include \<pqs/concepts/associated/dimension_list.hpp](https://github.com/kwikius/pqs/blob/master/src/include/pqs/concepts/associated/dimension_list.hpp)

#### Description
A list of [base_quantity_exponents](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) representing a dimension.

###### Example

```c++
   auto constexpr acc = abstract_length_v / pow<2>(abstract_time_v) ;

   static_assert( dimension<decltype(acc)>);
   static_assert( is_simple_dimension_list<decltype(acc)>);

   // convert to fixed_string in the S.I. system using utf8 encoding
   auto constexpr acc_str_si = 
      dimension_to_fixed_string<
         si_measurement_system,charset_utf8
      >(acc);

   // convert to fixed_string in fps system
   auto constexpr acc_str_fps = 
      dimension_to_fixed_string<
         imperial_measurement_system,charset_utf8
      >(acc);

   std::cout << "acc_v1 dimension in S.I. = " << acc_str_si <<'\n';
   std::cout << "acc_v1 dimension in f.p.s = " << acc_str_fps <<'\n';

   auto constexpr acc_v2 = abstract_length_v * pow<-2>(abstract_time_v); // alternate form

   static_assert( acc_v2 == acc ); 

example output : acc_v1 dimension in S.I. = m⋅s⁻²
                 acc_v1 dimension in f.p.s = ƒƫ⋅s⁻²
```

#### Notes
* A single element dimension_list is replaced by its element.<br/>
* A zero element dimension_list is replaced by [dimensionless](https://github.com/kwikius/pqs/wiki/type-dimensionless).

### Notation

| typename | type | notes |
|---|---|---|
| Dlist | dimension_list\< [base_quantity_exponent...](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent)> | |

| typename | model of | notes |
|---|---|---|
| Eb       | [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) | |

| value | type | notes |
|---|---|---|
| d  | Dlist | |
| d1  | Dlist | |
| d2  | Dlist | |
| dr  | Dlist | local result |
| e   | Eb | |

#### Provides

| concept | notes |
|---|---|
| [dimension](https://github.com/kwikius/pqs/wiki/concept-dimension)\< Dlist > | |

| expression | result | requires | notes |
|---|---|---|---|
| d1 * d2 | dr       | d1 != dimensionless/d2 | |
| d1 * d2 | dimensionless | d1 == dimensionless/d2 | |
| d1 / d2 | dr        | d1 != d2 | |
| d1 / d2 | dimensionless        | d1 == d2 | |
| e * d   | dr  |  | |
| d * e   |  dr | | |
| d / e   |  dr | | |
| e / d    |  dr | | |
| d * dimensionless | d | | |
| dimensionless * d | d | | |
| d / dimensionless | d | | |
| dimensionless / d | dr | | inverse of d |


