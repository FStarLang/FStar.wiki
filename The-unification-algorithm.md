# Documentation of the Unification Algorithm

## Discussion with Nik 18/5 (Draft, to edit)

For each toplevel definition, we accumulate guards. We discharge the guards at the end for each top level definition. This also call SMT. during type inference of this definition, we eagerly apply unification since the accumulated terms become too big. We also try to force unification when we must confirm correct typing (force trivial).

Since we apply SMT, we are not satisfied with unifiability and must have unifiers. Therefore, flex-flex pairs must disappear.

The idea is to postpone type inference and computation of WPs. Nik would like to apply unification eagerly right now, as is actually happening. 

Question: Nik said that the reason for eager unification is implicit arguments, but implicit arguments is calling SMT which happens at the end. So it seems that implicit arguments happens at the end anyway?

To proceed, we need to make all calls to SMT return a guard instead of doing anything (in Rel). At the end, we apply SMT on the accumulated guard for each top level.
 

## General Description

The algorithm is defined in the file `typechecker/FStar.TypeChecker.Rel.fs`

During type checking a guard containing all constraints is being built. When the guard is to be discharged, one calls `discharge_guard`. This method first tries to apply unification and if SMT is allowed, it then sends the updated obligation to SMT.

Before we try to apply unification, we translate the guard into a list of unification constraints (working list) in `wl_of_guard`. The unification problem might allow deferred problems or not (the working list `defer_ok` switch).

Then we can call the algorithm on the problem by recursing on the problems in the list.

Problems can be either computation constraints or typing constraints

### Typing constraints

In case deferring constraints is not allowed and the problem is not rigid-rigid or flex-flex, we try one of `solve_flex_rigid_join` and `solve_rigid_flex_meet`. Otherwise, we apply the main solving function `solve_t'`.

## Unification Cases (`solve_t'` in Rel, lines 1531 - 2231)

Unification applies different rules according to the two types we try to unify. In this section we describe the different possible cases. 

There are three possible relations: EQ (syntactic unification) and the two directions of the sub type relation. Apparently, syntactic unification is the first option on some common sub typing relations. I could not see back tracking applied. What happens if EQ is not the right relation to use?

### Identity

Checked first.

In case both sides are syntactically identical (using `BU.physical_equality`), we remove this problem and continue

From some reason, we check it twice! Remove one case.

### Rigid-rigid cases

This cases are dealt with first.

#### Comparing two universes

We call `solve_one_universe_eq`

#### Arrows

#### Abstractions

#### Refinements

### Flex-rigid cases

In these cases, we have a variable (or an application with a variable head - HO variable) on one side and a term on the other.

Flex-rigid cases are the most interesting ones. In FO, patterns and FCU, we just replace the variable with a version of the term on the other side.

In the other cases, a non-determinism exists in the problem since we might be able to unify the problem with two different substitutions. The imitate one tries to replace the variable with a term whose head is the same as the head of the other term (which is either a constant of a bvar). The project case tries to project one of the arguments into head position.

#### Equalities

This is the standard case where we compare them syntactically. We apply `solve_t_flex_rigid`.

#### Simple sub-typing

Covers when we have a variable on one side and a universe or an arrow type on the other. According to the comments:

> this case is so common, that even though we could delay, it is almost always ok to solve it immediately as an equality
> besides, in the case of arrows, if we delay it, the arity of various terms built by the unifier goes awry
> so, don't delay!

These sub-typing problems are treated as syntactical equality instead. Why is it almost always ok to solve them as equality? What happens in the cases it is not ok?

#### General sub-typing

If we can defer these problems, we do so. Otherwise,
 
### Flex-flex cases

Cases where we have variables on both sides. They have most general unifiers in patterns and FCU but might have inifinite minimal complete unifiers set otherwise.

Therefore, first-order, patterns and FCU should be applied eagerly, the rest should be deferred.

We call the `flex_flex` function