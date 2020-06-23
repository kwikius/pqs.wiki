## `concept concrete_quantity`

### description
represents a measurable quantity with a unit and a numeric_value.

### notation
| type  | model of          |
|------|-------------------|
| **_Q_**    | concrete_quantity |
| _U_    | unit              |
| _V_    | concrete_dimensionless_type      |

| value | type |
|---- | ---- |
| _v_ | _V_  |

### _**Q**_ requires:

| type_function | returns |
|----------------| --------|   
|  get_unit\<_**Q**_>    | _U_      |
|  get_numeric_type\<_**Q**_> | _V_ | 

