 | [Home](https://github.com/kwikius/pqs/wiki) |
 [SI System](https://github.com/kwikius/pqs/wiki/SI-measurement-system)|

#### Semantics of operations on quantities in PQS SI system
Tthe SI system strongly favours normative units over unit conversions.

The SI system classifies units into si units and non-si units , which The PQS implementation classifies as [normative_units and unit_conversions](https://github.com/kwikius/pqs/wiki/PQS-SI-system-units-classes).<a href="#note1" id="note1back"><sup>1</sup></a> . 

 PQS makes use of the distinction between normative and unit conversions in its semantics of operations for its si system implementation. Binary operations are designed to favour normative units over unit conversions and a unit_conversion may be converted to a normative_unit automatically in a binary operation.  In cases where  it is unclear what result unit should be returned Si units are favoured. This reflects the rules in the SI that "Only SI units and those units recognized for use with the SI are used to express the values of
quantities" <a href="#note2" id="note2back"><sup>2</sup></a>

#### Notes
- <a id="#note1" href="note1back">[1]</a> Note that both quantities with si units and quantities with non si units can be modelled in the SI system
- <a id="note2" href="#note2back">[2]</a> https://www.nist.gov/pml/special-publication-811/nist-guide-si-check-list-reviewing-manuscripts