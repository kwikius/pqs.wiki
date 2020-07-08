 | [Home](https://github.com/kwikius/pqs/wiki) |
 [Concepts](https://github.com/kwikius/pqs/wiki/Concepts) |
 [TypeTemplates](https://github.com/kwikius/pqs/wiki/TypeTemplates) |
 [Types](https://github.com/kwikius/pqs/wiki/Types) |
 [TypeFunctions](https://github.com/kwikius/pqs/wiki/TypeFunctions)  |
 [InlineConstants](https://github.com/kwikius/pqs/wiki/InlineConstants) |

#### Description
A string whose length is known at compile time and that can be used as a [NTTP](https://wg21.link/P0732) .

#### Acknowledgements
Thanks to [Matuesz Pusz](https://github.com/mpusz) for the fixed string code

### Notation

| value | type | notes|
|---|---|---|
| N | std::size_t | |

|typename | type | notes |
|---|---|---|
| CharT  |a character type | e.g char or [wchar_t](http://www.cplusplus.com/reference/cwchar/wchar_t/)|
| Cstr  | CharT[N + 1] | 
| FixedString   | basic_fixed_string<CharT,N> | |

| value | type | notes |
|---|---|---|
| cstr  | Cstr | |
| ch      | CharT | |
| str1 | FixedString | |
| str2 | FixedString | |
| str_r | FixedString | local result |

| expression| result | notes|
|---|---|---|
|FixedString(cstr) |  | implicit constructor |
|FixedString(ch) |  | implicit constructor |
| str1 + str2 | str_r |


