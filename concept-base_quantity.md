[Home](https://github.com/kwikius/pqs/wiki)

## concept base_quantity

### Description
A phenomenon considered fundamental within the [measurement_universe](https://github.com/kwikius/pqs/wiki/concept-measurement_universe).<br/>
https://en.wikipedia.org/wiki/International_System_of_Quantities#Base_quantities

### Notation

| type | model of | notes |
| -----|---------|-------|
| T    | base_quantity |
| Ta   | base_quantity | |
| Tb   | base_quantity | |
| Id   | [base_quantity_id](https://github.com/kwikius/pqs/wiki/concept-base_quantity_id) | |

## Requires

| concept | notes |
|---|---|
| [identity_meta_function](https://github.com/kwikius/pqs/wiki/concept-identity_meta_function)\<T> | |

| static_constant | result | |
|---|---|---|
| is_base_quantity\<T> | true  |

| type_function | result | notes | 
|----------------| --------|  --- | 
|  get_base_quantity_id\< _**T**_ >    | _Id_  |  return the universally unique base quantity id for the base_quantity|

## Provides
| concept | notes |
|---|---|
| [meta_totally_ordered](https://github.com/kwikius/pqs/wiki/concept-meta_totally_ordered)\<Ta,Tb> | uses its base_quantity_id to provide the sort order |

## References

https://en.wikipedia.org/wiki/International_System_of_Quantities#Base_quantities











