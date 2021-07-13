
|[PQS Si System](https://github.com/kwikius/pqs/wiki/SI-measurement-system)|
## SI units

The SI system identifies 2 classes of unit, [coherent units](https://en.wikipedia.org/wiki/Coherence_(units_of_measurement)) and [non-coherent](https://en.wikipedia.org/wiki/International_System_of_Units#Coherent_and_non-coherent_SI_units) units <a href="#note1" id="note1back"><sup>1</sup></a>. The SI also acknowledges other units outside the si which are associated with si units by means of [conversion factors](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor), which are also non coherent units .

#### Coherent units
Coherent units consist entirely of some product of [base_units](https://github.com/kwikius/pqs/wiki/SI-system-units/_edit#base-units). There is no use of conversion factors (including integer powers of 10).

#### Incoherent units
Incoherent units are related to coherent units by means of a conversion factor which can convert their numeric value to some value expressed in coherent units.

## SI units in PQS

The SI distinction into coherent and incoherent units allows incoherent units with conversion factors consisting of powers of 10. e.g kilometers megawatts, while excluding other units ( usually legacy units, generally with conversion factors that are not a simple power of 10).
PQS clarifies the distinction between first class and second class units by classifying first class SI units as SI normative units: 

* [Normative units](https://github.com/kwikius/pqs/wiki/si::normative_unit)
* [Base units](https://github.com/kwikius/pqs/wiki/si::base_unit) 
* [Unit conversions](#unit-conversions).

#### Unit conversions
PQS defines another class of units which includes non-coherent units that are not normative units. This class includes all the units from other measurements systems , such as the 'foot' length unit. It also incidentally may include units that happen to look normative in terms of their conversion factor but represent units in another unit system. The SI system considers these units second class citizens and does not recommend their use in calculations.

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Coherence_(units_of_measurement)
