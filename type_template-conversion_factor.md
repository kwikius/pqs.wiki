 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

## [Home](https://github.com/kwikius/pqs/wiki)

## type_template conversion_factor

## Description
A 'constexpr all the things' instantiable dimensionless_quantity representing a rational number raised to a rational exponent.

## Header 
[#include \<pqs/type_templates/conversion_factor.hpp>](https://github.com/kwikius/pqs/blob/master/src/include/pqs/type_templates/conversion_factor.hpp)

```c++
template <typename Multiplier, typename Exponent>
struct conversion_factor;

template <uintmax_t Mn,uintmax_t Md, int En, int Ed>
struct conversion_factor<std::ratio<Mn,Md>,unit_exp<En,Ed> > {
   using multiplier = typename std::ratio<Mn,Md>::type;
   using exponent = typename std::ratio<En, Ed>::type;
   static_assert( ( multiplier::num != 0 ) && ( multiplier::den != 0 )), 
      "conversion_factor : only non-zero multipliers allowed");
   using type =  conversion_factor<multiplier,exponent>;
};
```