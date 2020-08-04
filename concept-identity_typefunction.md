 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description
A type with a member `type` typedef which refers to itself

### Notation

| type | model_of |
|--- |-----|
| T  | identity_typefunction

#### Requires 
| type_expression | result | notes |
|------|----|----|
| T::type         | T | |

#### Provides

| concept | 
|---|
| [typefunction](https://github.com/kwikius/pqs/wiki/concept-typefunction)\<T>