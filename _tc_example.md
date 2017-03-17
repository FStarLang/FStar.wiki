# A full example of type checking a simple FStar program

## Description

In this example, we will try to type check the program
````
    module Simple
    val simple: x:int{x>=0} -> Tot int                                                                                                            
    let rec simple n =
      if n = 0 then 1 else n + (simple (n - 1))
````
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

For using the debugger, we skip tc_prims and jump to the declarations of Simple using the following debugger commands (shaolintl_two_phase_experiment 2c9771a7a3eb63c7d52ec6bcf3430f8c1c37adc0):
```
    set print_length 999999999999999999
    set print_depth 10000
    break @ FStar_Universal 362
    run
    break @ FStar_TypeChecker_Tc 2840
    run
```

#### Type declaration 1

The first [env]() and [se](https://gist.github.com/shaolintl/e4f4c0b5e42f90b3128894a9dbc09750) correspond to the type declaration
```
    val simple: x:int{x>=0} -> Tot int
```

1. Current uvs is []
* We use check_and_gen with the env from above and the type [t](https://gist.github.com/shaolintl/eb0cd28762de18a11ad7bf915939da55) to get [t](https://gist.github.com/shaolintl/1a4ea12410064e2dac20091eadd0bc3d) (uvs stays the same) 
* The last step used the env in order to populate the type with information such as the sort of `x` changed from Unknown to U_zero, positions are set of the different elements and in general types from Prims are assigned.
* We modify the declaration to contain the new t, push_sigelt it in the environment and return it

#### Program 1

The second [env]() and [se](https://gist.github.com/shaolintl/d39a4cf6da961ced1468e556481cd121) correspond to the program
```
let rec simple n =
      if n = 0 then 1 else n + (simple (n - 1))
```

1. The first part is to annotate all [lbs](https://gist.github.com/shaolintl/1bb991774f05e22a367ed0b99d8ad0f1) in the program using types from the declaration, if possible.
  1. On the first [lb](https://gist.github.com/shaolintl/6de76ab6fd7dfb51eab2db62a2e1936f)
  2. We are searching the env for the declared type of the label name [simple](https://gist.github.com/shaolintl/61ef733bbc33725f49a05f5a98aca316)
  3. We get the following [type annotation](https://gist.github.com/shaolintl/3b6432d0ed8688fcd131b498d0bed998) for the 'simple' program.
  4. We annotate the label with the above type to get an [annotated version](https://gist.github.com/shaolintl/029f2172464e7b4692ed4639a83c4e83)
  5. There are no more labels
2. We now compute qualifiers
  1. Since there are no qualifiers over this let program, we add the Visible_default qualifier
3. We type check the let declaraion
  1. We transform the (top level) let declaration into a [let term with an empty body](https://gist.github.com/shaolintl/24379ca47e21daeee60e1ce879c39156)
  2. We change the environment to mention that it is top level and should be generalized
  3. We call TcTerm.tc_maybe_toplevel_term on the let expression (see below) with the above environment
  4. We translate back the term into a top level declaraion
4. We add the returned [type checked top level let declaration](https://gist.github.com/shaolintl/6a3e2cec06d9bc9c710cc31a594f4028) to the environment (Env.push_sigelt)
5. We add the declaration to the exported values
6. We go to finish finish_partial_modul
  1. We set the previously computed exports into the module
  2. Since we are lax, we are not using Z3 to encode the module and try it out
7. We need to look deeper into type checking the let term and encoding the module for 
 
#### Term type checking of Program 1 let expression

1. We first compress the [expression](https://gist.github.com/shaolintl/0b3dab7221603b1983dd36dac914a5d4) into [this term](https://gist.github.com/shaolintl/20157945df24a423ce2aa78c88364692)
2. 