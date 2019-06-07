Effects in F* are currently specified in two ways:

* Primitive effects are given WP-semantics directly
* WP semantics for an effect are derived from the semantics of an underlying (restricted class of) computational monad (DM for free)

This note proposes a third way, a style of effect layering, obtained by combining aspects of the above two.

(The theory of yet another way of defined effects in F\* is being worked out in the DM for All project, but this note is, as yet, unrelated)

## Motivation: Error handling in Low*

Low\* code is compiled to C. C lacks an exception-handling mechanism. So, error handling code in Low\* is forced to handle errors manually. See, for example, https://github.com/project-everest/mitls-fstar/blob/master/src/tls/Negotiation.fst#L881

A standard way of dealing with this is to package exception handling as a monad. In fact, this is what we do sometimes in F\* too, especially in an unverified setting. See, e.g, https://github.com/project-everest/QUIC-FStar/blob/master/QUICFrame.fst#L331

However, packaging up exception handling in a user-defined error monad does not work well in combination with WP inference, requires using ad hoc do-notation rather than F\* built-in monadic-let syntax etc.

## An effect for error handling + state layered on top of State

```
let st_exn_wp (a:Type) = wp:((post:option a -> mem -> Type) -> mem -> Type){monotone wp}
let st_exn (a:Type) (wp:st_exn_wp a) =
    unit -> State (option a) wp
let st_exn_return ...
let st_exn_bind ... f g = fun () ->
   match f () with
   | None -> None
   | Some x -> g x ()
let st_exn_if_then_else ...

[total reifiable reflectable] layered effect {
   StateExn : a:Type -> st_exn_wp a -> Effect
   repr = st_exn;
   return = st_exn_return;
   bind = st_exn_bind; 
   ...
}
```

These definitions and the `layered effect` declaration introduce a new effect constructor `StateExn`, whose WP semantics is defined by the return, bind, wp_ite, etc. combinators (just as they do for primitive effects like PURE). But, `StateExn` has a computational representation in terms of `st_exn`, and the `reify` and `reflect` coercions move between this representation and the effect.

During extraction, the `StateExn` computation type is reified to its underlying representation---the extracted code explicitly processes exceptions via their representation, but the source code need not.

## An effect for a separation logic of resources

In https://github.com/FStarLang/FStar/blob/danel_lowstar_lens/ulib/LowStar.RST.fst#L131, we define `RSTATE`, an indexed effect layered again on FStar.HyperStack.ST.STATE, but this time encapsulating a separation logic of abstract resource.

At https://github.com/FStarLang/FStar/blob/danel_lowstar_lens/ulib/LowStar.RST.fst#L158 we define a custom rule for the sequential composition of `RSTATE` computations.

Whereas the StateExn example of the previous section encapsulated a certain computational monad, revealing it for extraction purposes, here the new effect layer simply packages new reasoning principles for `RSTATE` computations that are proven sound in terms of their underlying `STATE` represenations.

## Some technical requirements and non-requirements of layered effects

1. Layered effects can carry an arbitrary number and structure of indices following the result type, i.e., we allow `L a i1... in`. Unlike the WP index of existing F* effects, these indices need not form a monad or obey any predetermined structure.

2. For now we don't impose any restrictions on the generality of indices in the effect operations. For example, the bind may have the following shape, where `l a i1..in` is the representation of `L a i1..in`.

```
val bind_L #a #i1...#ip #b #j1 .. #jq #k1 .. #kn
        (f:l a i1 ... ip ... in)  //where indices from p+1 to n are computed somehow from i1 ... ip 
        (g: (x:a -> l b (j1 x) ... (jq x) ... (jn x)))  //where again indices beyond q, including jn, are some function of j1 ... jq
        (l b k1 ... kn)  //the indices k1 ... kn could also unconstrained here (the context may determine them)
```

This may make unification problems trickier (as opposed to if we enforce that the indices of `f` and `g` are all general), but we will see what kind of problems arise in practice.


3. Same goes for `return`, it could be of the form:

```
val return #a (x:a) : l a i1...in
```

or be general in some of the indices.

4. Sub effects between layered and non-layered effects are allowed, and again with no requirements on the indices generality.

E.g.,  this is allowed

```
sub_effect
 PURE ~> StateExn = st_exn_return
```

or sub-effecting with a layered effect on the left:

```
sub_effect
 L ~> M = (lift_L_M : #a #ii ... #in (f:l a i1...n) : m a j1 ... jn
```

Once again the lift could be general in any subset of the involved indices.

## Some observations

With this proposal, we are beginning to approach the generality of polymonads (in that indices have no prescribed structure) ... but not quite. Polymonads are even more unrestricted. http://www.cs.bham.ac.uk/~pbl/msfp2014/polymonad.pdf

This is also reminiscent of prior aborted attempts at indexed effects. But, again, not quite. For instance, prior attempts were trying to define and use a generic state monad as a computation type, juggle argument orders of effects etc. which led to many implementation pitfalls. But, it is quite close ...