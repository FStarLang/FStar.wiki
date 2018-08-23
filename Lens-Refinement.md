# Overview
The goal of this effort is to derive certified low-level F★ code, in particular code written in the Low★ subset of F★, from high-level purely functional code.

The effectful low-level programs operate on the F★'s model of C memory. The high-level program operates on an "
"abstract", purely-functional view of the low-level memory, which is more amenable to formal verification. We can transfer between the two representations of the memory different views of the state using a lens.

# High Level

# Low Level

# Roadmap 

# Known issues
* Investigate how we can support a richer type system for the source language, which currently excludes fancier types (e.g. refinements) 
* Right now we only support a fixed very specific representation of state. Investigate how we can generalize our state representation.

# Related Work 
possibly related work includes:
* qhasm
* [jasmin](https://acmccs.github.io/papers/p1807-almeidaA.pdf)]
* cryptol