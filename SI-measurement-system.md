 | [Home](https://github.com/kwikius/pqs/wiki) |
   [Systems](https://github.com/kwikius/pqs/wiki/Systems) | 
  [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

The PQS implementation of the [SI system of measurement](https://en.wikipedia.org/wiki/International_System_of_Units).


### Semantics of operations

Note : Understanding the semantics requires an understanding of [how PQS organises the SI unit classes](https://github.com/kwikius/pqs/wiki/PQS-SI-system-units-classes)


The semantics follows the SI logic that normative units should be favoured over unit conversions.

The SI system classes units into si units and non-si units. Note that both quantities with si units and quantities with non si units can be modelled in the SI system. 

 PQS makes use of the distinction between si and non si units in its semantics of operations for its si system implementation. Binary operations are designed to favour normative units over unit conversions and a unit_conversion may be converted to a normative_unit automatically in a binary operation.  In cases where  it is unclear what result unit should be returned Si units are favoured. This loosley reflects the rules in the SI that "Only SI units and those units recognized for use with the SI are used to express the values of
quantities"<a href="#note1" id="note1back"><sup>1</sup></a>

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://www.nist.gov/pml/special-publication-811/nist-guide-si-check-list-reviewing-manuscripts
