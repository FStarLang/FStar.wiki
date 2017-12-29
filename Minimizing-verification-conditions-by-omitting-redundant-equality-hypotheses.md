F*'s verification condition generation is, for the most part, syntax directed. Every `let` yields a `bind` in a VC; applications are monadic, yielding `bind`s of their own; lifts are inserted when sequentially composing computations in different monads, etc.Although the `bind`s and `lift`s are determined syntactically, it's less clear when exactly a `return` should be inserted. After all, in our formalizations of F*'s type system, the rule of `return` looks something like this:

```
G |- e : Tot t
----------------------------
G |- e : Pure t (return e)
```

which is clearly not syntax directed.

F*'s default implementation of this rule is in fact (roughly) to insert a return on every Tot value, see:

* [here](https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L122), followed by many other ad hoc insertions of returns, carefully crafted after much experience, but without any overarching principle. e.g., [here](https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L534),
[here](https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1304),
[here](https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1207),
[here](https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.Util.fs#L997),
[here](https://github.com/FStarLang/FStar/blob/d71d462b5fbe506158823fcd46609ca013688cf0/src/typechecker/FStar.TypeChecker.Util.fs#L683)
etc.
 
But, this is very inefficient, from multiple perspectives:

1. Each return introduces an indirection in a VC, as defined by Prims.pure_return, which introduces a quantifier an an equality hypothesis.

2. Each return turns a Tot term into a Pure term (GTot into Ghost), disabling various optimizations that apply when sequentially composing Tot/GTot terms, leading to further bloat.

3. The additional indirections are hard to predict, making it difficult to write tactics to process VCs after the fact, as noticed especially in the context of Vale.

4. The indirections block normalization, causing more proofs to have to be done equationally by the SMT solver.

# A strategy for inserting returns

In what follows, I'll mainly refer to Pure terms, treating Tot terms as a sub-class of Pure terms. What I say applies equally to Ghost and GTot terms.

### A: The main observation

Pure terms are self-specifying---F* and SMT can reason directly about their definitions. Naming sub-terms of a pure term in a VC is usually not necessary. As such, inserting a return on every Tot term is unnecessary. Instead, *let's aim to delay the insertion of a return* until 

a. the point where a pure sub-term `p` of a larger impure term is lifted to the impure effect of its context, since the larger impure term cannot be returned itself. Inserting a return on `p` at that point allows reasoning about the impure term in a VC while making use of the definition of its pure sub-term `p`.

b. the point where a pure term's computed type and effect are compared against its expected type and effect. A return at that point allows proving that the term has its expected type and effect relying on both on "intrinsic reasoning", using its computed type and effect, as well as "extrinsic reasoning", using its definition.

With this in mind here's how returns are now inserted in F*. 

### B: The form of return

First, rather than the simple return rule above, `FStar.TypeChecker.Util.maybe_assume_result_eq_pure_term` implements something that's closer to this:

```
G |- e : Pure t wp    [when should_return e t]
----------------------------------------------------------------------------
G |- e : Pure t (bind wp (fun x -> forall y. y==x /\ y == e ==> post y))
```

### C: Inserting returns on pure sub-terms of impure computations

1. Consider term `e` = `let x = (e1 <: M1 t1 wp1) in (e2 : Pure t2 wp2)`. If `M1` is not `Pure`, then the resulting term is not `Pure` either and `e` cannot be returned in its entirety. So, we insert a return on its pure sub-term `e2`. See [here (check_inner_let)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1930) and [here (sequencing with `;`)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L330)

2. Consider the application `(e_f <: Pure (x:t1 -> Pure t2 wp2)) (e_x <: M t1 wp1)`, where `M` is not `Pure`. This is interpreted as the monadic application `let f = e_f in let x = e_x in f x`. As in the previous case, although the pure sub-term `f x` is part of a larger impure term (because of `e_x` in effect `M`). So, we insert a return on `f x`. See [here (monadic_application)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1306)

3. Consider `match x with P1 -> (e1 : Pure t1 wp1) | P2 -> (e2 : M t1 wp2)`. Again, the entire match cannot be returned, since it has an impure sub-term. So, we insert a return on the pure branch `e1`. See [here (tc_eqn)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L1742) and its [call-site (bind_cases)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.Util.fs#L1066).

4. Consider the term `e` = `let rec f x = e_f in (e' : Pure t wp)`. The `let rec` always binds a lambda term, so it is always `Tot` (even though, of course, `e_f` may itself be effectful). Now, although `e` itself is a `Pure`, due to a limitation of the SMT encoding, local let rec terms cannot appear in a VC. (See issue #1362). This means that until the SMT encoding is capable of encoding inner let recs, `e` cannot be returned in its entirety. So, we insert a return around its pure sub-term `e'`. See [here (check_inner_let_rec)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L2027)

### D: Inserting returns when comparing the type of a computation with its expected type

1. When proving that a value `(v : t)` has its expected type `t'`, we DO NOT insert a return on the value. Instead, we compute a predicate `guard : t -> Type` which is sufficient to establish `t <: t' and simply apply `guard v`. See [here (value_check_expected_typ](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L116) and [here (check_and_ascribe)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.Util.fs#L1592).

2. When checking that a computation `(e : M t wp)` has an expected effect `M' t' wp'`, we try to insert a return on `e` first (i.e., in case `M` is `Pure` and `should_return` is true etc.) See [here (check_expected_effect)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L172)

3. When subsuming the result type of a computation `(e : M t wp)` to some other type `t'`, where `guard: t -> Type` is sufficient to establish `t <: t'`, we build the VC `  M.bind wp (fun x -> lift_Pure_M (Pure.assert (guard x) (Pure.return x)))`. See [here (comp_check_expected_typ)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.TcTerm.fs#L138) and [here (weaken_result_typ)](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.Util.fs#L1165).

### E: `should_return` and avoiding duplicate returns

All returns (except the return mentioned in D.3 above) are guarded by a `should_return` check. See its implementation [here](https://github.com/FStarLang/FStar/blob/ae972ca43973582c56e4bb5a976c58cd5640755d/src/typechecker/FStar.TypeChecker.Util.fs#L539).

`should_return (e : M t wp)` is true when all of the following conditions are true:
1. `M` is pure (or ghost)
2. The return type `t` is not `unit` or `squash`
3. The head symbol of `e` is not marked `irreducible`
4. `e` does not contain a `let rec`

Additionally, in `maybe_assume_result_eq_pure_term`, we include a check to ensure that in addition to `should_return (e : M t wp)` inserts a return only if `wp` doesn't already contain a return.



## Implicit returns in `bind`



 and sequentially composing `e1: M1 t1 wp1` and ` x:t1 |- e2 : M2 t2 wp2`, using `bind`. Let `M` be the least upper bound of `M1` and `M2`. In 

a. In case `M2` is Pure and `M` is not, we insert a `return'` on `e2 : M2 t2 wp2`. This roughly corresponds to interpreting `let x = e1 in e2` as `M.bind e1 (fun x -> lift_Pure_M (Pure.return e2))`

See

b. In case 
a. In case `M1` is `Pure` the resulting WP is

   `M.bind (lift_M1_M wp1) (fun (x:t1) -> lift_M2_M (M2.weaken_wp (x=e1) (wp2[e1/x])))`

   In other words, 
   
   - we strengthen the post-condition `e1: M1 t1 wp1` to record that `e1` actually computes `e1` itself (the `x=e1` part). This is tantamount to inserting a return.

   - Further, we substitute `x` for `e1` in the `wp2` allowing proofs involving `x` within `e2` to proceed by computation of `e1` (the `wp2[e1/x]` part)
  
   This may seem redundant, and it often is (see more below). But, the equality hypothesis provides connects `e1` to the result of the first computation, giving the SMT solver both the typing hypothesis `e1 : t1` as well as showing that it satisfies the post-conditions of `wp1`.
   




