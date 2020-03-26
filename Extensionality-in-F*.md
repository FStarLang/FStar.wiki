F* implements a type theory that is in many ways extensional. In particular, any equalities in the context can be directly used by the SMT solver without any kind of casts. Previous formalizations of F* (e.g. [microF*](https://www.fstar-lang.org/papers/mumon/)) had in fact 2 rules that together allow us to convert with *SMT* equalities:
```
G |= t1 == t2   G |- t2 : Type
------------------------------ :: S-Conv
G |- t1 <: t2

G |- e : t1    G |- t1 <: t2
---------------------------- :: Subsumption
G |- e : t2
```

One way to think about SMT equality is as a very strong notion of definitional equality, at least since it plays that role in the conversion rule. In F*'s prelude `==` is defined as `squash (equals x y)` though, and for that definition it is clear that:
1. `equals x y -> x == y` (so equality reflection)
2. `x == y -> equals x y` (by the conversion rules above)

So `==` is also provably equivalent to propositional equality.
One can prove this equivalence in F*:
```fstar
open FStar.Squash
let reflection a (x : a) (y : a) (h:equals x y) : Tot (x == y) = return_squash h
let conversion a (x : a) (y : a) (h:(y == x)): Tot (equals x y) = Refl
```
Yet the way `G |= t1 == t2` is actually implemented is via a complex encoding into SMT. Hopefully that encoding exactly corresponds to `equals x y`, otherwise it would all break down. In particular, if we were able to prove `~(equals x y)` for something the SMT can prove equal, or `equals x y` for something the SMT can prove unequal we would immediately have an inconsistency.

One [interesting feature](https://github.com/FStarLang/FStar/issues/1542#issuecomment-424042418) of the SMT encoding is that for efficiency it maps typed equality in F*:
```fstar
type eq2 (#a:Type) (x:a) (y:a) :logical = squash (equals x y)
```
to **untyped** equality in SMT. This allows the SMT solver to equate and substitute things which in F* would have different times. Since F* also has subtyping, this makes F* incompatible with the usual formulations of functional extensionality (see below) and predicate extensionality, but the consequences seem deeper than this and yet to be fully explored.

## Functional extensionality

Since it is known that
1. [F*'s untyped equality/substitution is incompatible with vanilla functional extensionality](https://github.com/FStarLang/FStar/issues/1542) and
2. In Extensional Type Theory one can *prove* functional extensionality (e.g., [see section 1.1 here](https://hal.archives-ouvertes.fr/hal-01849166))

one might wonder how comes F* is still consistent. There are various theories:
1. F* doesn't have full equality reflection (step 1)
2. F*'s definitional equality is not a congruence (step 2)
3. None of the above (since F* definitely [has eta](https://github.com/FStarLang/FStar/issues/1542#issuecomment-424959066))

Here is an incomplete attempt at proving `fun_ext` in F*:
```fstar
module FunExt

open FStar.Calc

let eta #a (#b:a -> Type) (f: (x:a -> b x)) :
  Lemma (f == (fun (x:a) -> f x)) = ()

let congruence_arrow #a (#b:a -> Type) (f g:(x:a -> b x)) :
  Lemma (requires (forall x. f x == g x))
    (ensures (fun (x:a) -> f x) == (fun (x:a) -> g x)) = admit()

let fun_ext #a (#b:a -> Type) (f g: (x:a -> b x)) :
  Lemma (requires (forall x. f x == g x)) (ensures (f == g)) =
  calc (==) {
    f;
    == { eta f }
    (fun (x:a) -> f x);
    
    == {congruence_arrow f g}
    
    (fun (x:a) -> g x);
    == { eta g }    
    g;
  }
```
