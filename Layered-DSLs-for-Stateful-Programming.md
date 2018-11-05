# Overview
The goal of this effort is to derive certified low-level F★ code, in particular code written in the Low★ subset of F★, from high-level purely functional code.

The effectful low-level programs operate on the F★'s model of C memory. The high-level program operates on an
"abstract", purely-functional view of the low-level memory, which is more amenable to formal verification. We can transfer between the two representations of the state using a lens following ideas from biderectional programming.

# High Level
At the high-level end we have functional programs written in a monadic style, that operate on a specific state representation. Right now the high level state is a pair of machine integers (type state = mint * mint) but we intent to generalize it. 

High-level computations are programs written in the state monad, indexed by a `wp`:
```type comp_wp 'a (wp : hwp_mon 'a) = s0:state -> PURE ('a * state) (wp s0)```

# Low Level

# Meetings 

# TODOs
* Generalize the state
* Tactic rewriting

# Related Work 
possibly related work includes:
* qhasm
* [jasmin](https://acmccs.github.io/papers/p1807-almeidaA.pdf)
* cryptol