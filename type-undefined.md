 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |

#### Description

The undefined type is useful to represent invalid constructs.
Conceptually\:
```c++
template <typename T>
concept any = !std::is_same_v<T,undefined>;
```

An attempt to instantiate the type will result in an error.