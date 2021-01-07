 | [Home](https://github.com/kwikius/pqs/wiki) |
   Systems |
  [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Systems

The library provides a set of concepts and associated functions to implement [measurement_systems](https://github.com/kwikius/pqs/wiki/concept-measurement_system).

To exercise the concepts in the library the following measurement systems have so far been implemented:
* [SI measurement system](https://github.com/kwikius/pqs/wiki/SI-measurement-system)
* [Imperial measurement system](https://github.com/kwikius/pqs/wiki/Imperial-measurement-system)

TODO: Fold the following text into the documentation for the various measurement systems.

PQS has implemented 2 [measurement_systems](https://github.com/kwikius/pqs/wiki/concept-measurement_system), the [SI system](https://en.wikipedia.org/wiki/International_System_of_Units) and the [Imperial system](https://en.wikipedia.org/wiki/Imperial_units) , with support for a further one, [natural units](https://en.wikipedia.org/wiki/Natural_units) , to be added. 

_To a large extent these are as they are currently, to show and test the flexibility of the library in regards to customising the semantics of the library for different measurement systems_.

The imperial system currently implements a default behaviour which combines ad hoc units in arbitrary ways ( This was for compatibility with mp-units, but ultimately it may be best to make the si semantic the default), while the si system imposes a discipline where incoherent units <a href="#note1" id="note1back"><sup>1</sup></a> ( which are provided for in the SI system library) are converted to coherent units in any binary operation involving coherent and incoherent units. This semantic is  compatible with the spirit of the SI, which sees incoherent units as legacy units.  More about this si semantic here: https://github.com/mpusz/units/pull/55

Implementation for customisation of the multiplication semantic the SI system can be seen here <a href="#note2" id="note1back"><sup>2</sup></a>: https://github.com/kwikius/pqs/blob/master/src/include/pqs/systems/si/quantity/times.hpp

In the natural units system it is planned to use a different semantic again making all quantities coherent using the mechanisms experimented with in the [quan](https://github.com/kwikius/quan-trunk) library as shown here:

https://github.com/kwikius/quan-trunk/blob/master/quan_matters/examples/make_coherent.cpp <br>
https://github.com/kwikius/quan-trunk/blob/master/quan/fixed_quantity/operations/make_coherent.hpp <br>
https://github.com/kwikius/quan-trunk/blob/master/quan/meta/log10_ratio.hpp <br>
https://github.com/kwikius/quan-trunk/blob/master/quan_matters/examples/log10_Incoherent_units_idea.cpp <br>

Further documentation is planned. Meanwhile consult the [\<pqs/systems>](https://github.com/kwikius/pqs/tree/master/src/include/pqs/systems) directory for more details.

#### Notes
- <a id="note1" href="#note1back">[1]</a> https://en.wikipedia.org/wiki/Coherence_(units_of_measurement) <br>
_**N.B :  The idea of coherence is extended to include units with [conversion_factors](https://github.com/kwikius/pqs/wiki/type_template-conversion_factor) whose multiplier is 1 and a non zero rational base 10 exponent. since these units retain this notation of coherence in multiplication( the exponents are just added and the result remains coherent in the extended sense) A simple example of this type of unit is the unit for a length in millimetres rather than metres.**_

- <a id="note2" href="#note1back">[2]</a> More detailed documentation on implementing custom semantics for a measurement_system is planned.
