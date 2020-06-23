`concept concrete_quantity`

### description
represents a measurable quantity with a unit and a numeric_value.

|type  |    model of       |
|------|-------------------|
| Q    | concrete_quantity |

requires
   type_expression
   get_unit<Q>     returns a model of unit  
   get_numeric_type<Q> returns a model of numeric_type

