``# A full example of type checking a simple FStar program

## Description

In this example, we will try to type check the program

    module Simple
    val simple: x:int{x>=0} -> Tot int                                                                                                            
    let rec simple n =
      if n = 0 then 1 else n + (simple (n - 1))

In order to be able to use the ocaml debugger, we need a lighter version of prims.fst (especially without recursive definitions). The version I have been using is [prims.fst](https://gist.github.com/shaolintl/28b079e4a62267e7fac785aa6d1db82c).

This experiment was started on 7/3/2017 by @shaolintl

## Goals

1. Allow @shaolintl to understand what is going on in the type checker, how SMT obligations are generation and how the communication between the type checker and the solver is happening.
2. Have an easy to read example that everybody wanting to understand the tc algorithm (As of the date above) can read
3. Use it to try out @aseemr experiment of breaking the type checking into two phases (see [this page](https://github.com/FStarLang/FStar/wiki/type_checker_brainstorming)).
4. Have one place where all data structures accumulated during the process can be analyzed.
 
## Type checking

### Preparation

1. FStar.Main: we call batch_mode_tc on the file containing the program
2. FStar.Universal: After type checking the modified prims using tc_prims, we get [prims_mod]() [dsenv](https://gist.github.com/shaolintl/7542d170c1cd20b053aca84f721f9c55) and [env]()
3. FStar.Universal: we now proceed to the type checking of Simple
4. FStar.Universal: We have one file only so we jump to tc_one_file using env and dsenv
5. FStar.Universal: We parse the file using dsenv and the filename
6. FStar.Universal: We can Tc.check_module on the module and env
7. FStar.TypeChecker.Tc: We override lax definition in env according to if we should verify the specific module
8. FStar.TypeChecker.Tc: We override is_iface (interface) and admit (not verify) in env
9. FStar.TypeChecker.Tc: We are now type checking the module declarations (tc_decls)
10. FStar.TypeChecker.Tc: We start type checking and elaborating the declarations

### Type checking declarations (FStar.TypeChecker.Tc)

We process declaration by declaration using tc_decl.
tc_decl does also elaboration and therefore, it might return further declarations which should be parsed recursively. We will display for each rule the input and output environments, type checked and elaborated returned declarations as well as calls to further type checking.

For using the debugger, we skip tc_prims and jump to the declarations of Simple using the following debugger commands (master version 0cfdfabaf30467b617ecc789bcfa0778ae897644):
```
    set print_length 999999999999999999
    set print_depth 10000
    break @ FStar_TypeChecker_Tc 4199
    run
    run
    break @ FStar_TypeChecker_Tc 2808
```

#### Type declaration 1

The first [env]() and [se](https://gist.github.com/shaolintl/e4f4c0b5e42f90b3128894a9dbc09750) correspond to the type declaration
    val simple: x:int{x>=0} -> Tot int

1. Current uvs is []
* We use check_and_gen with the env from above and the type [t](https://gist.github.com/shaolintl/eb0cd28762de18a11ad7bf915939da55) to get [t](https://gist.github.com/shaolintl/1a4ea12410064e2dac20091eadd0bc3d) (uvs stays the same) 
