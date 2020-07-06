## Description
A custom dimension is a C++ class derived from a model of dimension, which the implementation detects as a custom dimension.
Custom dimensions are useful to distinguish dimensionally equivalent quantities that model different phenomena , such as torque and energy. The main practical use of a custom dimension is for output.

## Notation

| typename | model of | requires |  notes |
|---|---|---|---|
|  Dc       | custom_dimension  |  (! is_base_quantity_exp &&<br/> is_derived_from<base_quantity_exponent>) \|\|<br/> (! is_dimension_list &&<br/> is_derived_from<dimension_list>)
|  Ds | base_quantity_exponent \|\| <br/> dimension_list<base_quantity_exponent...>  |   |

## Provides

| concept |  notes|
|---|---|
| dimension\<Dc> |  |

|  type_function |  result | notes | 
|---|---|---|
| get_simple_dimension\<Dc> | Ds | Ds is a simple dimension dimensionally equivalent to Dc |