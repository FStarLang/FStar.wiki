F* implements a type theory that is in many ways extensional. In particular, any (propositional) equalities in the context can be directly used by the SMT solver without any kind of casts. Previous formalizations of F* (e.g. [microF*](https://www.fstar-lang.org/papers/mumon/)) had in fact 2 rules that together allow us to convert with *propositional* equalities:
```
G |= t1 == t2   G |- t2 : Type
------------------------------ :: S-Conv
G |- t1 <: t2

G |- e : t1    G |- t1 <: t2
---------------------------- :: Subsumption
G |- e : t1
```
