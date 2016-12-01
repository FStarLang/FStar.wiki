# Discussion from Nov 30, 2016

## Implementation strategy

By linking the OCaml native code compiler in the F* binary, per discussion with Jonathan. A bit technical but doesn't seem too hard.

CH: Does this mean that we're giving up the F# variant of the type-checker? (for anything other than bootstrapping maybe?)

## Effect order

`Pure <: ML <: Tactic <: Meta`

## Meta effect

This is the ML effect with additional support for reading and writing the type-checker's internal state. Useful for implementing tactics as well as other meta-programs such as:
- the Dijkstra monad transformations
- parser and pretty printer extensions
- program generation, e.g. by [lightweight modular staging](https://scala-lms.github.io/)
- ...

Internal state includes:
- list of top-level definitions
- typing context

As in Lean, we will provide an `expr` data type that exposes the internal term representation of F*. Uses of `expr` are compiled directly to uses of F*'s internal data types.

## Tactic effect

The tactic effect is a subeffect of Meta that's aimed at preserving soundness, by only allowing the type-checker's internal state to be changed in safe ways. It can still read the internal state without further restrictions.


