## `concept concrete_quantity`

### description
represents a measurable quantity with a unit and a numeric_value.

### notation
|type  | model of          |
|------|-------------------|
| Q    | concrete_quantity |
| U    | unit              |
| V    | concrete_dimensionless_type      |

Q requires:

|  type_function | returns |
|----------------| --------|   
|  get_unit\<Q>    | U      |
|  get_numeric_type\<Q> | V | 

