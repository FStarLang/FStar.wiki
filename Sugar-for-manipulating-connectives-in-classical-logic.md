Working directly with FStar.Squash and FStar.Classical is tedious.

Instead, F* provides syntactic sugar to manipulate the five main connectives used in the classical logic fragment of F*. These connectives are:

1. forall
2. exists
3. implies
4. and
5. or

The syntactic sugar encapsulates the main proof rules for these connectives.  As is traditional, the proof rules for each connective come in two flavors. 

* Introduction rules: These are rules that allow you to prove a formula beginning with a given connective. Sugar for the introduction rules begin with the `introduce` keyword. The rough syntactic form of an introduction rule is

```
introduce <some formula>
with <some arguments>
and <some more arguments or proof terms>
```

The shape of the rule varies depending on the head constructor of the introduced formula.

* Elimination rules: These are rules that allow you to make use of an already proven formula of a given connective, and to derive another formula from it. Sugar for the elimination rules begin with the `eliminate` keyword.

The rough syntactic form of an elimination rule is

```
eliminate <some formula>
returns <some other formula>
with <some arguments>
and <some more arguments or proof terms>
```

Again, the shape of the rule varies depending on the head constructor of the eliminated formula.

## Universal quantifier: forall

Universally quantified formulas have the shape `forall x1...xn. p`.

This formula is itself sugar for a more basic type defined in `prims.fst`.

```
forall (x:t). p = squash (x:t -> GTot (p x))
```

That is, a `forall x. p` is a squashed ghost function, returning a proof of `p x` for every `x`. 

However, proving `forall x. t` by directly building a term of this type, while possible, is very cumbersome. This is particularly true when quantifying over multiple arguments. For instance, `forall x y. p` would be `squash (x:t -> GTot (squash (y:t' -> GTot (p x y)))`.

Likewise, given a proof of `forall x. p x`, apply it to a particular `v` and obtaining `p v` is also cumbersome.

Instead of building these proof terms directly, a typical usage in F* is to rely on the SMT solver to reason with this connective. However, one often needs more control. For the most precise control one can use a tactic, though that requires a different level of expertise. The sugar described below is a middle ground---it allows one to more carefully control how these connectives are manipulated, while still staying within F* rather than stepping to the meta level with a tactic.

### Introducing a universal quantifier

Given a lemma proving `x:a -> y:b -> z:c -> squash (p x y z)`, one can turn it into a `squash (forall x y z. p x y z)` by doing:

```
let test_forall_intro_1 #a #b #c (p: a -> b -> c -> Type)
                      (f:(x:a -> y:b -> z:c -> squash (p x y z)))
  : squash (forall x y z. p x y z)
  = introduce forall x y z. p x y z
         with f x y z
```

Alternatively, working only with `Lemma` rather than `squash` (which is often more idiomatic), one can write:

```
let test_forall_intro_2 #a #b #c (p: a -> b -> c -> Type)
                      (f:(x:a -> y:b -> z:c -> Lemma (p x y z)))
  : Lemma (forall x y z. p x y z)
  = introduce forall x y z. p x y z
        with f x y z
```

In the syntax

```
introduce forall x1 .. xn. p
with proof
```

The binders `x1...xn` are in scope for both `p` and `proof`, where `proof : squash p` or, equivalently, `proof : Lemma p`.

#### How it is desugared
You can mostly ignore this, but in case you're wondering how this sugar is implemented, in fstar-mode.el, the emacs mode, you can inspect a term after it has been desugared (using C-c C-s C-p). For `test_forall_intro_2` the desugaring is:

```
  let  test_forall_intro_2  : 
      p: (_: a -> _: b -> _: c -> Prims.Tot Type0) ->
      f: (x: a -> y: b -> z: c -> FStar.Pervasives.Lemma (ensures p x y z))
    -> FStar.Pervasives.Lemma (ensures forall (x: a) (y: b) (z: c). p x y z) = fun p f ->
    FStar.Classical.Sugar.forall_intro a
      (fun x -> forall (y: b) (z: c). p x y z)
      (fun x ->
          FStar.Classical.Sugar.forall_intro b
            (fun y -> forall (z: c). p x y z)
            (fun y ->
                FStar.Classical.Sugar.forall_intro c
                  (fun z -> p x y z)
                  (fun z -> f x y z <: Prims.squash (p x y z))))
```

## Eliminating a universal quantifier

```
elim_forall (x1..xn). P
      using (v1 ... vn)
```

To prove `squash (p [v1...vn/x1...xn])`

First, an auxiliary combinator to deal with the double squashing of forall.

```

let bind_squash_forall (x:squash (forall x. p)) (k: (x:t -> GTot (p x)) -> squash a)
     : squash a
     = bind_squash f (fun f' ->
       bind_squash f' (fun f'' ->
       k f''))
```

Its desugaring, first for a unary version:

```
elim_forall (f:squash (forall x. p))
      using v
```

desugars to


```
bind_squash_forall f  (fun f' ->
return_squash (f'' v))
```

An n-ary version desugars as follows:

```
elim_forall (f:squash (forall x1 ... xn.. p))
      using (v1, ..., vn)
```


```
bind_squash_forall f  (fun f1 ->
bind_squash_forall (f1 v1) (fun f2 ->
bind_squash_forall (f2 v2) (fun f3 ->
...
return_squash (fn vn))))
```

## Introducing an existential quantifier

```
intro_exists x1 ... xn. p
       using (v1 ... vn)
```

Proves `squash (exists x1 ... xn. p)`
if `squash (p[v1...vn/x1...xn])` is provable.

We first define an auxiliary:

```
exists_intro_squash
   (#a: Type)
   (p: (a -> Type))
   (witness: a)
   (x:squash (p witness))
 : squash (exists (x: a). p x)

```

The unary variant desugars to

```
exists_intro_squash #_ (fun x1 -> p) v1 ()

```

The n-ary variant desugars to

```
let e_n = exists_intro_squash _ (fun xn -> p[v1..v_{n-1}/x1..x_{n-1}]) vn () in
let e_{n - 1} = exists_intro_squash _ (fun x_{n-1} -> exists xn. p[v1..v_{n-2}/x1..x_{n-2}]) v_{n-1} e_n in
...
exists_intro_squash _ (fun x1 -> exists x2...xn. p) v1 e2
```


## Eliminating an existential quantifier

```
elim_exists x1...xn. P to Q
      using e
```

which proves `squash Q` given `squash (exists x1..xn. P)`.

First, a derived combinator to handle the double squashing of exists:

```
val bind_squash_exists (_:squash (exists (x:t). p)) (f: (x:t -> squash (p x) -> squash a)) : squash a
```

This desugars as follows:

```
    bind_squash_exists (() : squash (exists x1..xn. P)) (fun (x1:_) (p1:squash (exists x2...xn) ->
    bind_squash_exists p1 (fun (x2:_) (p2:_) -> ...
    ...
    bind_squash_exists pn (fun (xn:_) (pn:_) -> 
    (e : squash Q)))
```

## Introducing an implication

```
intro_implies P Q
        using x.e
```

proves `squash (P ==> Q)`

by desugaring to

```
let f (x:squash P) : squash Q = e in
return_squash (arrow_to_impl #P #Q f)
```

## Eliminating an implication

Probably not very useful, but included for completeness

```
elim_implies P Q
       using e
```

proves `Q` from `P ==> Q` and `P`.

by desugaring to

```
impl_to_arrow #P #Q (():squash (P ==> Q)) (e:squash P)
```

## Introducing a disjunction

Probably not very useful, but included for completeness

```
intro_or_left P Q
        using e
```

```
intro_or_right P Q
         using e
```

desugars to

```
or_intro_left #P #Q (e:squash P)
```

```
or_intro_right #P #Q (e:squash Q)
```

## Eliminating a disjunction

```
elim_or P,Q to R
    using x. e1
    and   y. e2
```

First, a derived construct:

```
val or_elim_squash: #p:Type ->
                    #q:Type ->
                    pf:squash (p \/ q) ->
                    #r:Type ->
                    l: (squash p -> squash r) ->
                    r: (squash q -> squash r) ->
                    squash r
```


The syntax desugars to


```
or_elim_squash #P #Q () #R
    (fun (x:squash P) -> e1 <: squash R)
    (fun (x:squash Q) -> e2 <: squash R)
```

## Introducing a conjunction

Not particularly useful, included for completeness:

```
intro_and P Q
    using e1
    and   e2
```

desugars to

```
and_intro #p #q (e1 : squash p) (e2: squash q) : squash (p /\ q)
```

## Eliminating a conjunction

```
elim_and P Q to R
    using x y. e
```

desugars to

```
let f (x:squash p) (y:squash q) : squash r = e in
and_elim #P #Q ((): squash (P /\ Q)) f
```

## Examples

More to follow once I have something implemented and can quote some real code samples.

### Proving a quantified implication

If you want to prove `forall x1...xn. p ==> q`, you would write


```
intro_forall x1...xn. p ==> q
using (
  intro_implies _ _
  using x. ( e : squash q)
)
```

Notice, that the sugar is integrated with F\*'s type inference, so you
can leave holes like `_` and let F\* infer the instantiations.

### Excluded middle

Excluded middle is just a special case of `elim_or`

So, one would write

```
elim_or p ~p to q
  using _. e
   and  _. e'
```

If `p` is a big formula, one could always write

```
let p = complex_formula in
elim_or p ~p to q
  using _. e
   and  _.e'
```

