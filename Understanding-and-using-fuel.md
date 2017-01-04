Consider the following program:

```
module Test

let l1 = [ 0 ]
let l3 = [ 0; 0; 0 ]
let l5 = [ 0; 0; 0; 0; 0 ]

let a1 =
  assert (List.Tot.length l1 = 1)
```

In order to prove the assertion, the following happens:
- the type `list` is encoded to z3
- the definition of `length` is also encoded to z3
- z3 finds a proof that makes the assertion succeed; in effect, this amounts to unfolding the definition of `length` at the level of the smt-solver (z3).

Naturally, the smt-solver should not infinitely expand definitions; therefore, F★, when encoding proof obligations to z3, includes a notion of "fuel", where each unfolding consumes a unit of fuel, and each inversion consumes a unit of _i_fuel.

For instance, the following will not succeed:

```
let a3 =
  assert (List.Tot.length (l1 @ l3 @ l5) = 9)
```

This is because z3 is not allowed to unfold at such a depth by default. If you really need to make the assertion above succeed, you can increase the amount of fuel as follows:

```
#set-options "--initial_fuel 10 --initial_ifuel 10"

let a3 =
  assert (List.Tot.length (l1 @ l3 @ l5) = 9)

#reset-options
```

Increasing the fuel is expensive: it means that z3 will explore more, deeper branches in the solving process, which can lead to increased verification times.

### Note

Such proof obligations could be reduced directly by F★'s normalizer, which is a symbolic evaluator for F★ total terms. We have not yet done the plumbing, but hopefully soon enough one will be able to write:

```
  assert (normalize (List.Tot.length (l1 @ l3 @ l5)) = 9)
```

**JP**: I think this has been implemented and the syntax is `assert_norm e`
