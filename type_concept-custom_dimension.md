##Description
A custom dimension is a C++ class derived from a model of dimension, which the implementation detects as a custom dimension.
Custom dimensions are useful todistinguish dimensionally equivalent quantities that model different phenomena , such as torque and energy. The main practical use of a custom dimension is for output.

## Notation

| typename | model of | requires |  notes |
|---|---|---|---|
|  D       | cusom_dimension  |  (!is_base_dimension_exp &&<br/> is_derived_from<base_dimension_exp>) \|\|<br/> (!is_dimension_list &&<br/> is_derived_from<dimension_list>)