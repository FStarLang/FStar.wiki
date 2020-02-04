_Polymonadic binds_ is a bleeding edge F* feature that allows the programmers to customize the `bind` combinator to be used when sequencing the two effectful computations in the typechecker. See [this file](https://github.com/FStarLang/FStar/blob/master/examples/layeredeffects/HoareSTPolyBind.fst) for examples.

Polymonadic binds are defined using the following syntax:

```
polymonadic_bind (M, N) |> P = e
```

where `M`, `N`, and `P` are effect names, and `e` is a term.

The type of `e` must have the following shape:

```
a:Type -> b:Type -> <... some binders ...> -> f:M.repr a i_1 ... i_n -> g:(x:a -> N.repr b j_1 ... j_m) -> P.repr b k_1 ... k_p
```

(For indexed effects, the `repr` is as defined in the effect, for `wp` effects, `repr` is just a thunked `unit -> M a wp` computation.)

When sequencing two computations `e1` and `e2` (e.g. `let x = e1 in e2`) where `e1:M a ...` and `e2:N b ...`, the typechecker uses the polymonadic bind --- if it exists -- to derive the resultant type. If there does not exist a polymonadic bind, the typechecker goes the traditional F* route (look for lub of `M` and `N` in the effect lattice and combine after lifting).

In order to maintain coherence between the effects lattice and the polymonadic binds, the typechecker enforces the following restrictions:

* When defining a polymonadic bind `polymonadic_bind (M, N) |> P = e`,

  * There should not already exists another polymonadic bind `(M, N)`
  * It should not be possible to bind an `M` with an `N` computation using the effects lattice

* When defining a lift `M ~> N`

  * For all new paths `P ~> Q` that the lift induces, there must not already exist a polymonadic bind `(P, Q) |> R`.