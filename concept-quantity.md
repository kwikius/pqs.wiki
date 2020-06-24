### Description
A measurable quantity with a unit and a numeric_value.

### Notation
| type  | model of          | notes |
|------|-------------------| ---- | 
| **_Q_**    | quantity | |
| _U_    | unit              | |
| _V_    | dimensionless_quantity  |    |

| value | type | notes 
|---- | ---- | --- |
| **_q_** | **_Q_** | |
| _v_ | _V_  | |

### Requires: 
note: A model of `quantity` must meet the following requirements:

| concept | notes
| --- | --- |
| scalar< _**Q**_ >  | |

note: A model of `quantity` must implement the following requirements:

| type_function | result_type | notes | 
|----------------| --------|  --- | 
|  get_unit\< _**Q**_ >    | _U_      |  |
|  get_numeric_type\< _**Q**_ > | _V_ |  |

| static_constant  | type | value | notes |
| --- | --- | --- | --- |
| is_quantity< **_Q_** > | bool | true | |

| function | result | notes |
| ---------| --------| -----------|
| get_numeric_value( **_q_** ) | _v_ | The numeric value of **_q_** |

