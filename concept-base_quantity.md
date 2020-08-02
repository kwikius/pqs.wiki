 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
A base quantity <a href="#note1" id="note1back"><sup>1</sup></a> is a phenomenon considered fundamental within the [measurement_universe](https://github.com/kwikius/pqs/wiki/concept-measurement_universe).

### Notation

| type | model of | notes |
| -----|---------|-------|
| Qb    | base_quantity |
| Qba   | base_quantity | |
| Qbb   | base_quantity | |
| IdQb   | [base_quantity_id](https://github.com/kwikius/pqs/wiki/concept-base_quantity_id) | The unique base quantity id for Qb |
| Eqb | [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) | |

| type name | type template
|---|---|
| R  |ratio|

#### Provides
| concept | notes |
|---|---|
| base_quantity\< Qb > | |
| [meta_totally_ordered](https://github.com/kwikius/pqs/wiki/concept-meta_totally_ordered)\<Qba,Qbb> | uses their base_quantity_ids to provide the sort order |

| typedef | result | notes | 
|----------------| --------|  --- | 
|  get_base_quantity_id\< Qb >    | IdQb | |
| make_base_quantity_exp\< Qb, R> | Eqb | construct a [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) |

#### Requires
| concept | notes |
|---|---|
| [identity_typefunction](https://github.com/kwikius/pqs/wiki/concept-identity_typefunction)\<Qb> |  |

| static_constant | result | notes |
|---|---|---|
| impl::is_base_quantity_impl\<Qb> | true  | states that Qb fulfills the requirements below |

| [typefunction](https://github.com/kwikius/pqs/wiki/concept-typefunction) | result | notes | 
|----------------| --------|  --- | 
|  impl::get_base_quantity_id_impl\< Qb >    | IdQb | |
| impl::make_base_quantity_exp_impl\< IdQb, R> | Eqb | construct a [base_quantity_exponent](https://github.com/kwikius/pqs/wiki/concept-base_quantity_exponent) |


#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/International_System_of_Quantities#Base_quantities
