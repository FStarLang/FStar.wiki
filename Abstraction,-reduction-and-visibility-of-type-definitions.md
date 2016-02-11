The qualifiers that one can use in front of a `type` definition has been overhauled in the universes rewrite; as of 02/11/2016, the behavior described below is the one that corresponds to the `--universes` flag of F★.

### Type qualifiers in the new universes-F★

The **`assume`** keyword binds an existentially-quantified, abstract type. No further assumptions are made about `t`. The binding shall not be followed by a definition (i.e. no `= …` after `assume type t`).

```
assume type t
```

The **`new`** keyword, which can only be used in conjunction with **`assume`**, further states that the type is distinct from all other types. One can observe the difference by passing `--log-smt-queries` to F★.

```
assume new type t
```

The **`private`** keyword (on a `type` or `let` definition) states that the name will not be bound outside of the current module. This means that the user cannot mention the type; but other names may mention this type.

```
module Foo

private type t
val f: t → ...
```

The user, outside of module `Foo`, cannot refer to the type `t`; the type-checker will still refer to it, though, when manipulating the type of `f`.

The **`abstract`** keyword is mutually exclusive with **`private`**; it hides a type definition outside of the current module.

```
module Foo

abstract type t =
  | A of u

val f: x:t{is_A x} → ...
```

When outside of module `Foo`, the definition above is equivalent to:

```
module Foo

assume type t
private val A: u → t
private val is_A: t → bool
```

The reason is that, again, other exported names may refer to the type, or its projectors / discriminators.


> Note: 