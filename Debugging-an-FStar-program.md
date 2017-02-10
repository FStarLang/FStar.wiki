# Debug levels

The `--debug_level` option allows to specify how verbose and which informations should be output when running the FStar compiler.
The basic levels are *Low*, *Medium*, *High* and *Extreme*.

Aside from this linear hierarchy you can have some more debugging information for some specific part of the compiler using arcane keycode which are found by reading directly in the compiler sources (`sed -e '/Binary/d' -e 's/.*Options.Other "\(\S*\)".*/\1/' <(git grep "Options.Othe") | sort | uniq` kind of does the trick) 

- ED : effect declaration and DM4F elaboration
- Encoding
- EQ
- ExplainRel
- Exports
- Extraction
- Gen
- Implicits
- LogTypes
- Norm
- Pat
- print_normalized_terms
- QuasiPattern
- Range
- RefEq
- Rel
- RelCheck
- Return
- Simplification
- SMTEncoding
- SMTQuery
- SMTEncodingReify -- prints the result of reification