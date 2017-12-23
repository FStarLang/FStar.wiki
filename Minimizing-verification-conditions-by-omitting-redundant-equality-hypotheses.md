F*'s verification condition generation is, for the most part, syntax directed. Every `let` yields a `bind` in a VC; applications are monadic, yielding `bind`s of their own; lifts are inserted when sequentially composing computations in different monads, etc.Although the `bind`s and `lift`s are determined syntactically, it's less clear when exactly a `return` should be inserted. After all, in our formalizations of F*'s type system, the rule of `return` looks something like this:

```
G |- e : Tot t
----------------------------
G |- e : Pure t (return e)
```

which is clearly not syntax directed.

F*'s default implementation of this rule is in fact (roughly) to insert a return on every Tot value, see:

[[https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L122]]

Followed by many other ad hoc insertions of returns, carefully crafted after much experience, but without any overarching principle. e.g.,

[[https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L534]]

[[https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1304]]

[[https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1207]]

[[https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.Util.fs#L997]]

[[https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.Util.fs#L683]]
etc.
 
But, this is very inefficient, from multiple perspectives:

1. Each return introduces an indirection in a VC, as defined by Prims.pure_return, which introduces a quantifier an an equality hypothesis.

2. Each return turns a Tot term into a Pure term (GTot into Ghost), disabling various optimizations that apply when sequentially composing Tot/GTot terms, leading to further bloat.

3. The additional indirections are hard to predict, making it difficult to write tactics to process VCs after the fact, as noticed especially in the context of Vale.

4. The indirections block normalization, causing more proofs to have to be done equationally by the SMT solver.

### Towards a better design for when returns are inserted

In what follows, I'll mainly refer to Pure terms, treating Tot terms as a sub-class of Pure terms. What I say applies equally to Ghost and GTot terms.

**The main observation**: Pure terms are self-specifying---F* and SMT can reason directly about their definitions. Naming sub-terms of a pure term in a VC is usually not necessary. As such, inserting a return on every Tot term is unnecessary. Instead, let's aim to delay the insertion of a return until the point where a pure sub-term `p` of a larger impure term is lifted to the impure effect of its context. Inserting a return on `p` at that point allows reasoning about the impure term in a VC while making use of the definition of its pure sub-term `p`.

With this in mind
