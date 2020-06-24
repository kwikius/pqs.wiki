### description
A measurable quantity with a unit and a numeric_value.

### notation
| type  | model of          | notes |
|------|-------------------| ---- | 
| **_Q_**    | concrete_quantity | |
| _U_    | unit              | |
| _V_    | concrete_dimensionless  |    |

| value | type | notes 
|---- | ---- | --- |
| **_q_** | **_Q_** | |
| _v_ | _V_  | |

### _**Q**_ requires:

| type_function | returns | notes | 
|----------------| --------|  --- | 
|  get_unit\<_**Q**_>    | _U_      |  |
|  get_numeric_type\<_**Q**_> | _V_ |  |

| static_constant  | type | value | notes |
| --- | --- | --- | --- |
| is_concrete_quantity< **_Q_** > | bool | true | |

| function | returns | notes |
| ---------| --------| -----------|
| get_numeric_value( **_q_** ) | _v_ | The numeric value of **_q_** |

