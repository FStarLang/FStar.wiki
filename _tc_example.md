# A full example of type checking a simple FStar program.

## Description

In this example, we will try to type check the program

    module Simple
    val simple: x:int{x>=0} -> Tot int                                                                                                            
    let rec simple n =
      if n = 0 then 1 else n + (simple (n - 1))

In order to be able to use the ocaml debugger, we need a lighter version of prims.fst. The version I have been using is [prims.fst](https://gist.github.com/shaolintl/28b079e4a62267e7fac785aa6d1db82c).

