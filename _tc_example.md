# A full example of type checking a simple FStar program

## Description

In this example, we will try to type check the program
````
    module Simple
    val simple: x:int{x>=0} -> Tot int                                                                                                            
    let rec simple n =
      if n = 0 then 1 else n + (simple (n - 1))
````In order to be able to use the ocaml debugger, we need a lighter version of prims.fst (especially without recursive definitions). The version I have been using is [prims.fst](https://gist.github.com/shaolintl/28b079e4a62267e7fac785aa6d1db82c).

[A possible proof](_proof_ex)

This experiment was started on 7/3/2017 by @shaolintl

Running with --debug_level Extreme --debug simple gives the following [output](https://gist.github.com/shaolintl/5372d3f3ea57ee7f3d3ee5da88dc29e3)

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

1. We first compress the [expression](https://gist.github.com/shaolintl/24379ca47e21daeee60e1ce879c39156)  from before into [this term](https://gist.github.com/shaolintl/20157945df24a423ce2aa78c88364692)
2. We now call check_top_level_let_rec on the expression, containng this [lbs](https://gist.github.com/shaolintl/880491e3eeb6bfda70642baedae06e63)
3. We set Env.instantiate_imp=true
4. Calling Subst.open_let_rec does nothing on top level letrecs
5. We clear the expected_typ field in env
6. We update the labels and the env (we have only one label in this example)
    1. We extract the let rec annotations by calling (in our case) Subst.open_univ_vars
        1. This function takes the empty univ_vars we have right now and the term and is supposed (it seems) to replace the variable names in the term with new names
        2. In our case, there are no univ_vars so the function does nothing
    2. We push the (empty list of) univ_vars to the env
    3. We call Syntax.Subst.unascribe on the [label.lbdef]  (https://gist.github.com/shaolintl/6e38004d8f2f36c88c18da7d1cb76a22) which, since the term is not    Tm_ascribed, does nothing
    4. The type remains the same as extract_let_rec_annotation told us not to check the type
    5. We now set the new env
        1. First we check if there is a termination check
        2. We check the type, it is an arrow type to [int](https://gist.github.com/shaolintl/fc19ffb99223f7ab34f0cddb8033901d)
        3. What does we do to it? and to the rest of the type? It is handled by the function arrow_formals_comp (check Syntax.Subst 854)
        4. Anyway, there is a termination check since the function's type is Tot and also Env.should_verify env is true (we are trying now with lax=false)
        5. We add to the env.letrecs the [lb](https://gist.github.com/shaolintl/de9bfd43104410681f0c800aa58bb3a2) with type [t](https://gist.github.com/shaolintl/4dbb24c0c5a91ce51ce5064238608712)
    6. We set lb to contain [lbtyp=t](https://gist.github.com/shaolintl/4dbb24c0c5a91ce51ce5064238608712), lbunivs=univ_vars=[] and [lbdef=e](https://gist.github.com/shaolintl/77880f9a544c6859c30170cea5a7f28c)
    7. We return the constructed lb and env computed in the previous step
7. So far,we have taken care of the top_level part by building the correct environment, etc., we now go to actually check the let_recs by calling check_let_recs on the [lb](https://gist.github.com/shaolintl/c82a7f7942ea3c38a58d020c388cdabf)
    1. We start by tc_tot_or_gtot_term using the [lb.lbdef](https://gist.github.com/shaolintl/116246bda5797863f601fc9260134801) against [lb.lbtyp](https://gist.github.com/shaolintl/5f0e2adebe02dbc3e4fc3fb595bcb865) which is stored in the environment as the target type
    2. We start by type checking the term using tc_maybe_toplevel_term env [e](https://gist.github.com/shaolintl/f9d4c4fc34206b49061939ee9d096dab)
    3. Call tc_value on env e

Here starts the interesting part of type checking the term:
(fun n -> (match (op_Equality n@0 0) with
 12   | true  -> 1
 13   |_  -> (op_Addition n@1 (simple (op_Subtraction n@1 1)))))  

against the type:
(x:(x#6:int{(b2t (op_GreaterThanOrEqual x@0 0))}) -> Tot int)

1. Type checking an abstraction with [binders](https://gist.github.com/shaolintl/b670a04e3e5bc50e51d840907c1b325e) and [body](https://gist.github.com/shaolintl/0abcfe06951248a023ffb0f1d707b0cf)
    which should follow the rule (from EMF*)
     S; G      |- t : Type_i
     S; G, x:t |- e : C
    ------------------------------------- [T-Abs]
     S; G |- fun (x:t) -> e : (x:t -> C)
2. We use the [expected type](https://gist.github.com/shaolintl/e3d1940d403e986eea92065a4e2bbd8f) in the environment (and then reset it) with the body of the abstraction to compute the [expected function type]()
3. Matching on the expected type, we get that it is an arrow with [bs_expected](https://gist.github.com/shaolintl/4bf6eaa2597d2b8c9fe0e903a84ab852) and [c_expected](https://gist.github.com/shaolintl/32c1a2790b7a9ef46f2eb4349ab4ccf2)
4. We check the binders ([bs](https://gist.github.com/shaolintl/f7f7083687bc403d0d08bb6e1ee07638) against [bs_expected](https://gist.github.com/shaolintl/4bf6eaa2597d2b8c9fe0e903a84ab852)) using check_binders. Both lists contain only one element.
    1. We first compute the [expected_t](https://gist.github.com/shaolintl/591b47957a63cd797999f411c731bba3)     based on the sort of the expected binder and (the empty) subst.
    2. The meta data of the bs of the program is Unknown and therefore we just set it to the expected type
    3. We push the new [binder](https://gist.github.com/shaolintl/db852beefddba91b5db1cf54b6f13e4c) into the environment. Since we have only one binder, we dont care about extending the substs.
    4. Where do we check the first obligation above?
         S; G      |- t : Type_i
       Is it implicit since we created t in the function signature?
    5. The number of binders of expected and actual types is the same and we skip the handle_more function
    6. We didnt create any other guard except the trivial_guard

This process continues to compute the [expected type of the let statement](https://gist.github.com/shaolintl/c877381b86f143e402065e652d3a0122), [binders](https://gist.github.com/shaolintl/8955d9a27ba5608a0e184c2d7e041a43), [letrecs](https://gist.github.com/shaolintl/8d066532d66c6a1900f46b8a096e1389), [computation](https://gist.github.com/shaolintl/761bce2bff1b869ec079f5c3e890fc97), [body](https://gist.github.com/shaolintl/d7033ae62763c4930074721a046f7802) and [guard](https://gist.github.com/shaolintl/ade819bf7b82e5050a8d34f26b2b94e1).
