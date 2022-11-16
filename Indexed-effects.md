## Indexed effects definition

An indexed effect is defined as a representation `repr` and effect combinators `return`, `bind`, `if_then_else`, and `subcomp`. F* requires these combinators to have a certain shape. For example, `bind` for an indexed effect must have the form:

```
bind : a:Type -> b:Type -> bs -> f:repr a is -> g:(x:a -> repr b js) -> repr b ks
```

where `bs` are some binders and `is`, `js`, and `ks` are terms for effect indices of the computations `f`, `g`, and the resulting computation. As is usual with dependent arrows, binders `bs` may occur free in `is`, `js`, and `ks`.

Similarly, `return`, `if_then_else`, and `subcomp` have the following expected shapes:

```
return : a:Type -> x:a -> bs -> repr a is
```

```
if_then_else : a:Type -> bs -> f:repr a is -> g:repr a js -> p:bool -> Type
```

and the body of `if_then_else` definition must be a `repr`.

```
subcomp : a:Type -> bs -> f:repr a is -> PURE (repr a js) wp
```

There are also lifts whose general shape is (for lift from effect `M1` to `M2`):

```
lift_M1_M2 : a:Type -> bs -> f:repr1 a is -> PURE (repr2 a js) wp
```

where `repr1` and `repr2` are the effect representations for `M1` and `M2`.

For `wp`-based effects, such as `PURE`, the representation is: `unit -> M a wp`. So a lift from `PURE` to `M` may look like:

```
lift_PURE_M : a:Type -> wp:pure_wp a -> f:(unit -> PURE a wp) -> PURE (repr a is) wp_res
```

## Applying indexed effects combinators

Once an indexed effect is defined, F* uses these combinators to typecheck computations in the effect. For example, for some code like:

```
let x = e1 in
e2
```

where `e1 : M a es1` and `e2 : M b es2`, F* would use the `bind` combinator of `M` to compute the resulting computation type.

The way a `bind` combinator is applied is as follows. Suppose the `bind` has the shape:

```
bind: a:Type -> b:Type -> bs -> f:repr a is -> g:(x:a -> repr b js) -> repr b ks
```

F* then:

* creates fresh unification variables for binders in `bs`,
* substitutes those binders with corresponding unification variables in indices `is`, `js`, and `ks`,
* unifies substituted `is` with `es1`, effect indices for `e1`
* unifies substituted `js` with `es2` (effect indices for `e2`), and
* returns the final computation type as substituted `M b ks`

Other combinators are similar.


## Typechecking the unification solutions

The unification variables for the `bs` binders are solved by the unifier. As is the case with all the unifier solutions, these solutions are typechecked by the core typechecker, which could potentially result in smt guards.


## Substitutive indexed effects

The indexed effects combinators are quite free-form. There is no restriction on the binders `bs`, so they are quite flexible.

However, this flexibility comes at a cost. The implementation solves these binders using unification, and then those solution are core typechecked, potentially resulting in more proof obligations.

Instead if we follow a stricter shape on these effect combinators, then F* can solve these `bs` binders using only substitutions, and without any unification, and hence, without any additional typechecking and guards for unification solutions. This is also better for performance.

These stricter indexed effects are called substitutive indexed effects and have following shapes.

Let's take the example of an effect with two indices of types `t1` and `t2`, generalization to arbitrary number of indices is straightforward.

### `return`

The shape of a substitutive `return` remains the same as the general indexed effects case:

```
return : a:Type -> x:a -> bs -> repr a e1 e2
```

The binders in `bs` are still solved using unification, `e1` and `e2` are the effect indices of the `return`.

### `bind`

The shape of a substitutive `bind` is as follows:

```
bind : a:Type -> b:Type -> f1:t1 -> f2:t2 -> g1:(a -> t1) -> g2:(a -> t2) -> bs -> f:repr a f1 f2 -> g:(x:a -> repr b (g1 x) (g2 x)) -> repr b ks
```

I.e.: the two type binders, binders for indices of the `f` computation (in order), binders for indices of the `g` computation abstracted over `x:a` (in order), some optional `bs` binders, and then the `f` and `g` computations. In this case, only `bs` are solved using unification, `f1`, `f2`, `g1`, `g2` are solved by substitution.

Sometimes it may be the case that only some of the `g_i` binders can be abstracted over `x:a`. For example, `bind` for a graded state monad looks like:

```
bind : a:Type -> b:Type -> grade_f:grade -> grade_g:grade -> f:repr a grade_f -> g:(x:a -> repr b grade_g) : repr b grade_g
```

To allow for such cases, in substitutive indexed effects, the `g_i` binders may be mixed, i.e. some may be abstracted over `x:a`, and some may not be. Those that are abstracted over are solved by substitution, but those that are not fallback to unification. Note that they still need to be in the order though.

### `if_then_else`

```
if_then_else : a:Type -> f1:t1 -> f2:t2 -> g1:t1 -> g2:t2 -> bs -> f:repr a f1 f2 -> g:repr b g1 g2 -> p:bool -> Type
```

with the body being a `repr` term as usual. As before, `f1`, `f2`, `g1`, `g2` are solved by substitution, and (optional) `bs` by unification.

### `subcomp`

```
subcomp: a:Type -> f1:t1 -> f2:t2 -> g1:t1 -> g2:t2 -> bs -> f:repr a f1 f2 -> PURE (repr b g1 g2) wp
```

In practice, we have found that most effects can be made substitutive.

If an indexed effect is not substitutive, then F* emits a warning at the time of typechecking the effect.