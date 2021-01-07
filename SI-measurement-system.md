 | [Home](https://github.com/kwikius/pqs/wiki) |
   [Systems](https://github.com/kwikius/pqs/wiki/Systems) | 
  [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

The PQS implementation (pqs.SI) of the [SI system of measurement](https://en.wikipedia.org/wiki/International_System_of_Units).

There are 2 classes of unit in the SI system; coherent units and non-coherent units <a href="#note1" id="note1back"><sup>1</sup></a>.

#### Normative units
pqs.SI defines a class of normative units, which includes both coherent units and coherent units multiplied by 10 raised to an integer power ( e.g 1 millimetre is 1 metre *10^-3 ) <a href="#note2" id="note1back"><sup>2</sup></a>.

#### Unit conversions

pqs.SI defines another class of units which includes non-coherent units that are not normative units. This class includes all the units from other measurements systems , such as the 'foot' length unit. It also incidentally may include units that happen to be normative in terms of their conversion factor but represent units in another unit system.
   
### Semantics of operations
  pqs.SI operations are designed to favour normative units over unit conversions and in fact a unit_conversion may be converted to a normative_unit automatically in a binary operation.

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Coherence_(units_of_measurement)
- <a id="note2" href="#note1back">[2]</a> SI Units made using the [standard SI prefixes](https://www.bipm.org/en/measurement-units/prefixes.html) are all normative units.