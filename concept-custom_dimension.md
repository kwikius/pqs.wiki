 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
A custom dimension is a C++ class derived from a model of simple_dimension, which the implementation detects as a custom dimension.
A custom dimension is mainly useful to create a [named_dimension](https://github.com/kwikius/pqs/wiki/concept-named_dimension) to distinguish dimensionally equivalent quantities that model different phenomena , such as torque and energy,  for custom output.

### Notation

| typename | model of | implies |  notes |
|---|---|---|---|
|  Dc       | custom_dimension  |  (! is_base_quantity_exp &&<br/> is_derived_from<base_quantity_exponent>) \|\|<br/> (! is_dimension_list &&<br/> is_derived_from<dimension_list>)
|  Ds | [simple_dimension](https://github.com/kwikius/pqs/wiki/concept-simple_dimension) |   |

#### Provides

| concept |  notes|
|---|---|
| dimension\<Dc> |  |

|  type_function |  result | notes | 
|---|---|---|
| get_simple_dimension\<Dc> | Ds | dimensionally_equivalent<Ds,Dc> == true  |