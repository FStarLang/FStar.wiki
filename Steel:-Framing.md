This page presents the handling of the separation logic framing in Steel.

The frame rule is at the core of separation logic, enabling modular reasoning. In its simplest form,
it is defined as follows: If a computation `e` admits the separation logic Hoare Triple `{P} e {Q}`,
then a framed version `{P * F} e {Q * F}` is derivable for any frame `F`.

The composition rule is also standard: If we have two computations `e1` and `e2` with triples `{P1} e1 {Q1}` and `{P2} e2 {Q2}`, and if `Q1 ==> P2`, then the triple `{P1} e1; e2 {Q2}` is admissible.

In a simple setting, proving the equivalence of separation logic assertions (that we will name `slprop`s from now on) is straightforward. Let us consider `P = p_1 * p_2 * p_3` and `Q = q_1 * q_2`.
`(slprop, *, emp)`, where `emp` is the empty separation logic assertion forms a commutative monoid,
hence any rearrangement of `p_1, p_2, p_3`, such as for instance `p_3 * p_1 * p_2` is equivalent to `P`.
As such, we can rearrange the `slprop`s inside both `P` and `Q` in some canonical order, and then efficiently check whether `q_1, q_2` is a subset of `p_1, p_2, p_3`. If so, we can conclude that `P ==> Q`.

Determining separation logic implication in Steel is unfortunately harder: `slprop`s are dependently-typed,
and they are also allowed to contain program implicits that have not yet been inferred. To simplify the problem, we will instead consider separation logic equivalence.
Even though the separation logic in Steel is affine, we leave it to the user to explicitly drop unwanted
`slprop`s to derive an implication from an equivalence.

The rest of this page presents our (partial) decision procedure to automate frame inference, as well as program implicits resolution when used in `slprop`s. First, we use layered effects to automatically insert
frames when needed, and collect a list of separation logic constraints.
These constraints are then deferred to a tactic, which chooses the next constraint to be solved, and calls
a decision procedure attempting to prove equivalence.
If this decision procedure succeeds, program implicits and frames in the constraint are resolved.

# Collecting Separation Logic Constraints
## Inserting frames during composition
Framing is often required when composing two computations, such as `{P} e1 {Q}` and `{R} e2 {S}`. We can frame `e1` with an `fp:slprop`, and `e2` with an `fp':slprop` to obtain `{P * fp} e1; e2 {S * fp'}` as long as `Q * fp ==> R * fp'`. For instance, if `e1` and `e2` are reads to two different references `r1` and `r2`, 
we wish to automatically infer the triple `{pts_to r1 * pts_to r2} read r1; read r2 {pts_to r1 * pts_to r2}` in Steel.

But inserting a frame at each composition leads to having to infer many frames, and applying the frame rule several times to the same computation. For instance, when composing `e1`, `e2` and `e3`, we would first add a frame for the composition of `e2` and `e3`, and then another for the composition of `e1` and `e2; e3`. Instead, we wish to only frame each computation once.

To distinguish between framed and not-yet framed computations, we define two effects `SteelF` and `Steel`.
In the first case, computation types will be of the form `SteelF a (pre * ?f) (fun x -> post x * ?f)` where `?f:slprop` is a metavariable to be solved. In the `Steel` case, computation types do not contain metavariables. `SteelF` is only intended as an internal artifact; users should always specify their functions using the `Steel` effect.

## Polymonadic binds and subcomps

TODO: Show signatures, relation between the two effects

## Atomic subcomputations

When reasoning about concurrent programs and invariants, Steel relies on a model of total, atomic actions, which are a sub-language of Steel functions where general recursion is enabled. In the framework, atomic computations have their own effect `SteelAtomic` which is a subeffect of `Steel`.

The specifics of the `SteelAtomic` effect are orthogonal to the framing problem, and `SteelAtomic` and `Steel` share their separation logic structure. We define two effects `SteelAtomic` and `SteelAtomicF` similarly to `Steel` and `SteelF` with the appropriate polymonadic binds and subcomps. The separation logic constraints collected are identical to the ones for general `Steel` computations, and also deferred to the same tactic.

# Scheduling Constraints during Solving
* First indirection eqs
* Subcomp for return slprop
* Return eq
* Scheduling of the rest of the constraints

# Inferring implicits
* Go over tactic

# Adding Implicit Dynamic Frames
* Separate the goals, solve them next

# Known Issues
* Refinement subtyping
* Normalization of functions containing pattern matching
* No Steel <: Steel subcomp
