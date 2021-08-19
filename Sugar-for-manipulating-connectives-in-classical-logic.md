***THIS IS STILL ONLY A PROPOSAL***

Working directly with FStar.Squash, FStar.Classical,
FStar.ExcludedMiddle and Fstar.IndefiniteDescription is tedious.
Syntactic sugar would help.

The classical connectives we have are:

1. forall
2. exists
3. implies
4. and
5. or

For all these connectives, we provide sugar to introduce and eliminate
them.

The general structure is for each connective C, we have a pair of notations
```
intro_C ...
  using ...
```
and


```
elim_C ...
 using ...
```

where, in each case, the first line describes how to instantiate a
given proof rule, and the `using` provides other parameters to the
proof rule, including proof terms, values to instantiate etc.

Not all these sugars are useful (e.g., `intro_and` and `elim_and`),
but we include them all for completeness.

## Introducing a universal quantifier

This first one is a very slight improvement over the lemma notation.

```
intro_forall (x1...xn).{:pattern pats} P
using ( ... some proof of P .. )
```

where the patterns are optional.

To prove `squash (forall x1..xn.{:pattern pats} P)`

It desugars to

```
let _fresh_name_ (x1...xn)
  : Lemma (ensures Q)
          [SMTPat pats]
  = ... some proof of Q ...
in
_fresh_name_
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

