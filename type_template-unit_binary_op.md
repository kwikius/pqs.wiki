#### Description
 [expression template](https://en.wikipedia.org/wiki/Expression_templates) used to compose units for output using `*` and `/` operators.

#### Example\:

```c++

  basic_quantity<
      decltype(  si::mass_unit::g() * si::area_unit::mm2() / si::time_unit::min())),
      double
   > q{123.45};

   output<charset_utf8>(std::cout,q) <<'\n';

sample output :123.45 g⋅mm²⁄min
```