#### Description
 expression template used to compose units for output using `*` and `/` operators.

#### Example\:

```c++
  using namespace pqs;

  basic_quantity<
      decltype( si::length_unit::mm() / si::time_unit::min() ),
      double
   > q{123.45};

   output<charset_ascii>(std::cout,q) <<'\n';

sample output :123.45 mm/min
```