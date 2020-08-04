 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
expression template <a href="#note1" id="note1back"><sup>1</sup></a> used to compose units for output using `*` and `/` operators.

#### Example\:

```c++

  basic_quantity<
      decltype( si::mass_unit::g() * si::area_unit::mm2() / si::time_unit::min() ),
      double
   > Q{123.45};

   output<charset_utf8>(std::cout,Q) <<'\n';

sample output :123.45 g⋅mm²⁄min
```

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Expression_templates