# Optimizing the Generation of Verification Conditions

## Overview

F* generates unnecessary VC. This page will try to summarize these cases on simple examples per [issue 966](https://github.com/FStarLang/FStar/issues/966).

## Basic assertions

Given the program 
```
let test = assert ((1 - 1) == 0)
```

it translates to the VC is [Bloat1](https://gist.github.com/shaolintl/88d47a1a2aa7090303eda027e35d4b82)

For:

`let test = assert (normalize_term (length ([0] @ [0] @ [0; 0])) = 4)`

we have [VC](https://gist.github.com/krpcannon/68b1e4d2680066fa4b7af852bf9344c2)

## Assert_norm

## Matching and Conditions

Given the program:
```
let test x = match x with
| [] -> 0
| x::xs -> 1
```
The generated VCs are [Bloat2](https://gist.github.com/shaolintl/1bc7a2b61180b54db1bdf68d764539ed)

Given the program:
```
let test x = if (x > 0) then 1 else -1
```

The generated VCs are [Bloat4](https://gist.github.com/shaolintl/a4e5ebddfd8e2e35afd23d0c317f4c6b)
## Termination

The classical factorial total function 

```
let nat = x:int{x>=0}

val factorial: nat -> Tot nat

let rec factorial n =
        if n = 0 then 1 else Prims.op_Multiply n (factorial (n - 1))
```
generates [this](https://gist.github.com/krpcannon/e01fe8b5e8126c87f99e82fed081a3f2) VC query, and [this](https://gist.github.com/krpcannon/8d1c03779be4559e616f5ccce071e911) one without type annotation.

## Refinement types

## Sub-effecting

## Stateful

For:

```
val incr : r:ref int -> St unit

let incr r = r := !r + 1
```
We have [VC](https://gist.github.com/krpcannon/b97c2f344ab9fcd1a6c02889a51d78e8)