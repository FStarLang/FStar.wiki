F* implements a type theory that is in many ways extensional. In particular, any equalities in the context can be directly used by the SMT solver without any kind of casts. Previous formalizations of F* (e.g. [microF*](https://www.fstar-lang.org/papers/mumon/)) had in fact 2 rules that together allow us to convert with *SMT* equalities:
```
G |= t1 == t2   G |- t2 : Type
------------------------------ :: S-Conv
G |- t1 <: t2

G |- e : t1    G |- t1 <: t2
---------------------------- :: Subsumption
G |- e : t2
```

In particular, if `G |- x : A`, `G |- y : A` and `G |= x == y` then `G |= Id A x x == Id A x y` (by congruence with `Id A x` where we write `Id` for the propositional equality), so `G |= Id A x x <: Id A x y` and from `G |- refl : Id A x x` we obtain `G |- refl : Id A x y`.

Catalin: F* can indeed prove this, still I don't see what's the point:
```
let kenji a (x : a) (y : a{y == x}) : Tot (equals x y) = Refl
```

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
In the end, I (Catalin) don't think that thinking in terms of definitional vs propositional equality in the context of F* is very productive. The default equality in F* is SMT equality, which is not exactly either of these, but more like a combination of them?
