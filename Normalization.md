F\* supports normalization, or partial evaluation. At selected points in the codebase, F\* terms are *normalized*, using a symbolic evaluator, or normalizer, based on the Krivine Abstract Machine. For instance, before extracting a term, we normalize it.

The normalization depends on a selected set of steps; these are listed at https://github.com/FStarLang/FStar/blob/master/src/typechecker/normalize.fs#L44 -- for instance, extraction normalizes the body of let-bindings as follows:

```
                    let lbdef = N.normalize [N.AllowUnboundUniverses; N.EraseUniverses;
                                             N.Inlining; N.Eager_unfolding;
                                             N.Exclude N.Zeta; N.PureSubtermsWithinComputations; N.Primops]
                                tcenv lb.lbdef in
```