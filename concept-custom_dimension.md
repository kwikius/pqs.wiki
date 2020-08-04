 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description

A custom dimension is mainly useful to create a [named_dimension](https://github.com/kwikius/pqs/wiki/concept-named_dimension) to distinguish dimensionally equivalent quantities that model different phenomena , such as torque and energy,  for custom output.

### Notation

| typename | model of | implies |  notes |
|---|---|---|---|
|  Dc       | custom_dimension  |  (! is_base_quantity_exp\<Dc> && ! is_dimension_list\<Dc> )
|  Ds | [simple_dimension](https://github.com/kwikius/pqs/wiki/concept-simple_dimension) |   |

#### Provides

| concept |  notes|
|---|---|
| dimension\<Dc> |  |

| inline bool constant |  value |
|---|---|
| is_custom_dimension\<Dc> | true |

#### Requires

| inline bool constant  |  value| Notes |
|---|---|---|
| impl::is_custom_dimension_impl\<Dc> | true| states that Dc fulfills the requirements below |

|  typefunction |  result | notes | 
|---|---|---|
| impl::get_simple_dimension_impl\<Dc> | Ds | dimensionally_equivalent<Ds,Dc> == true  |



