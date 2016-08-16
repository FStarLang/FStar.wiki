Right now, if both `Y.fsti` and `Y.fst` exist, then `fstar Y.fst` will check the *interleaving* of `Y.fst` and `Y.fsti` (see [[F★ interfaces (split file, more complicated version)]]).

Assume the existence of `Y.fst`, `I.fsti`, `F.fst`, and `M.fst`. The proposal is as follows.

### Checking that module `Y` satisfies interface `I`

`Y.fst`:
```
module Y: I
// contents of module Y
```

**Semantics**: `fstar Y.fst` will check the *interleaving* of `Y.fst` and `I.fsti`.

Any reference to `Y` from another module will figure out that `Y` has been ascribed to `I`; such a reference "sees" `I`, not the implementation of `Y`.

### Parameterizing `F` over a module `X` satisfying `I`

`F.fst`:
```
module F(X: I)
```

`X` is a name, `I` is a reference to `I.fsti`.

**Semantics**: this is desugared to

```
module F
module X = I
```

### Instantiating `F` with `Y`

`M.fst`:
```
module M = F(Y)
```

**Semantics**: this desugars to

```
module M
[Y/X]F // substitute Y for X in F
```

or more prosaically:

```
module M
module X = Y
// contents of F
```