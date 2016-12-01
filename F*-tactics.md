# Discussion with Leo et al (Nov 30, 2016)



## Implementation strategy

By linking in the OCaml native code compiler, per dicussion with Jonathan.

## Effect order

Pure <: ML <: Tactic <: Meta

## Meta effect

This is the ML effect with additional support for reading and writing the type-checker's internal state. Useful for implementing tactics as well as other meta-programs such as:
- the Dijkstra monad transformations
- parser and pretty printer extensions
- ...

## Tactic effect

