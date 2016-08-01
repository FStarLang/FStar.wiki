# F* machine integers

## Common representation

F* machine integers are all implemented in modules called `FStar.IntN` for signed integers, and `FStar.UIntN` for unsigned integers, where `N` is the number of bits the integer is encoded on.
Currently F* offers support for:
- char and unsigned char (`FStar.Int8` and `FStar.UInt8`)
- short and unsigned short (`FStar.Int16` and `FStar.UInt16`)
- int31 and unsigned int31, which are the OCaml native integers on 32-bit platforms (`FStar.Int31` and `FStar.UInt31`)
- int32 and unsigned int32 (`FStar.Int32` and `FStar.UInt32`)
- int63 and unsigned int63, which are the OCaml native integers on 64-bit platforms (`FStar.Int63` and `FStar.UInt63`)
- int64 and unsigned int64 (`FStar.Int64` and `FStar.UInt64`)
- int128 and unsigned int128 which are non-standard but supported by certain C compilers (`FStar.Int128` and `FStar.UInt128`)

All those modules have similar structures and expose the same operators:
- the `n` constant defines the number of bits the machine integer is encoded on.
- the `max_int n` and `min_int n` values define the maximum and minimum values that can be represented by the machine integers of the given module. (e.g. `-128` and `127` for shorts).
- [`add`|`sub`|`mul`] operators are **strictly non-overflowing** addition, subtraction and multiplication, which means that the proof system check the absence of overflows before typechecking.
- [`add`|`sub`|`mul`]`_mod` are addition, subtraction and multiplication with **wrapping** semantics.
- [`add`|`sub`|`mul`]`_underspec` are **underspecified non-overflowing** addition, subtraction and multiplication, which means that if the proof system cannot assert the absence of overflows, the result of the operation will be undefined.
- `div` and `rem` are the division and the remainder. For signed integers, those are the **flooring division** and the **signed remainder** and NOT the respective euclidian versions.
- `shift_left` and `shift_right` are the shift operators. The right operand must be smaller that the number of bits the integer represents (e.g. for an int32, the right operand has to be less than or equal to 31).
- `logand`, `logor`, `logxor` and `lognot` are bitwise operators to compute `&`, `|`, `^` and `~`.
- `eq`, `gte`, `gt`, `lte`, `lt` are boolean comparison that compute 'equals', 'greater than or equal', 'greater than', 'lower than or equal', 'lower than'.

For convenience, those modules also define infix operators for most of those functions, which is the usual infix operator post-fixed by the `^` symbol:
- [add|sub|mul] ==> [`+`|`-`|`*`]`^`
- [add|sub|mul]_mod ==> [`+`|`-`|`*`]`%^`
- [add|sub|mul]_underspec ==> [`+`|`-`|`*`]`?^`
- div ==> `/^`
- rem ==> `%^`
- shift_left ==> `<<^`
- shift_right ==> `>>^`
- logand, logor, logxor ==> `&^`, `|^`, `^^`