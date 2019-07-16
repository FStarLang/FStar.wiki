The Low* v3 project, whose scope is described in [[Elements of Low* v3]], has moved forward a lot during the summer of 2019. The backend of Low* v3 now includes the following elements :
* A library for managing permissions;
* Redefinition of the underlying `LowStar.Monotonic.Buffer` in favor of `LowStar.Array` that uses the permissions, with `share`, `merge` operations handling a new `loc_disjoint` pointer with a different permission id `pid`, as well as new `split` and `glue` operations that split a buffer into two sub-parts left and right of an arbitrary index, with two new `loc_disjoint` pointers returned; `LowStar.Monotonic.Buffer` is still expressible using `LowStar.Array` for backwards compability
* The `LowStar.RST` monad, an abstraction over ST for resource-based reasoning about stateful programs.
* `LowStar.RST.Array`, a resource abstraction over `LowStar.Array` to expose the new permission-specific and split-glue operations in a idiomatic separation-logic-compatible way;
* A distinction between "full resources" that can be deallocated and normal resources that can only be mutated at most (the address in memory should be preserved).

Users are expected to use mainly the `LowStar.RST.Array` library to implement and prove programs in the `RST` monad. However, such code currently is cumbersome to write, especially when framing is required. Hence, we propse syntax extensions to F* that could be elaborated to Low* v3 backend constructs, and ease the writing of programs in Low* v3.

## Inferring the list of resources in context

A Low* v3 program is a function with the `RST` effect. The `RST` effect expects to know what resources are in the context, which are actually the memory footprint of the function. A typical backend program would look like that for now:
```
val f : x: a -> y: b -> z: c -> RST d
  (to_resource x <*> to_resource y <*> to_resource z)
  (fun ret -> to_resource ret <*> to_resource x <*> to_resource y <*>)

let f x y z = 
  rst_frame 
    (to_resource x <*> to_resource y <*> to_resource z) // Specifies resources initially in the context
    (to_resource x <*> to_resource y) // Resources in context after framed execution
    (fun _ -> dealloc z);
  let ret = rst_frame 
    (to_resource x <*> to_resource y)
    (to_resource ret <*> to_resource x <*> to_resource y)
    (fun _ -> create ()) 
  in
  ret
```

`dealloc` and `create` are themselves `RST` functions that operate on a smaller footprint, and the `rst_frame` call is here to help F* select the small footprint from the big resource context. The frame is automatically inferred by tactic, and framed resources are ensured to be unmodified. 
However, you can see a lot of redundancy in the arguments of `rst_frame` : The first argument is the resource context at this point of the program. Can this resource be made implicit by F*, for instance by being a part of the `RST` monad ? The second argument, which is the resource context after the function call, can be inferred: the resource context after the function is just `delta <*> r_after_func` where `delta` is the framed resource unmodified by the function call and `r_after_func` is the resource context returned by the called function.

These two elements should reduce the arguments of `rst_frame` to only the function call. Then, we can propose a syntax extension that would resemble a C-like function call: 

```
foobar(arg1, arg2, arg3)
```
instead of 
```
rst_frame (fun _ -> foobar arg1 arg2 arg3)
```
It is worth noting that the `rst_frame` combinator would be used at each function call, even when no framing occurs. Even when nothing is framed, `rst_frame` might be needed for AC rewriting of starred resources in the presence of multiple arguments.

## Reasoning about resource permissions

We want `RST` functions signatures to characterize the permissions of the resources they take as arguments and that they return. Currently, permissions are specified in the `pre` and `post` of the `RST` effect because they depend on the heap. This is cumbersome, so we propose a syntax extension inspired from Rust to be able to specify these permissions as argument/return type refinements:

```
val f : x: &'p_x a -> y:  &mut b -> z: c -> RST (ret: &'p_x t)
  (to_resource x <*> to_resource y <*> to_resource z) // or (x <*> y <*> z) with a sugar and polymorphic as_resource ?
  (to_resource ret <*> to_resource x <*> to_resource y)
  (h0 -> ...) (h0 ret h1 -> ...)
  // AF: Should we have the annotations in the pre/post resources directly? For instance when permissions change through sharing?
```

`z: c` means that `z` is a full resource with permission 1 in heap `h0`. Then you have two qualifiers for "normal" resources, "&" and "&mut". "&" means that the permission should be above 0 (liveness), "&mut" means that the permission should be exactly one. All of the qualifiers for the argument would refer to the value of the permission in `h0`. The qualifier for the return type would refer to `h1`. Then, we propose optional name-binding for the values of the permissions of the arguments in the form of `'p_x`. More precise specification of permissions can still be done in `pre` and `post`. 

With this, one would still have to write in `post` that the permissions of the argument haven't changed during the function call (most frequent case). We could make that the default case, and specify a change in the permission of an argument resource with the syntax `x : &'(p_x -> new_p_x) a` (`p_x` is the permission of `x` in `h0`, `new_p_x` is the permission of `x` in `h1`. Be careful though : you cannot "lose permissions" so every permission change in the arguments will have to be compensated by the return type (special case for "freezing" value of resource though).

## Sharing elaboration

Right now, resource sharing is done via an explicit function call. However, we could introduce a syntactic sugar for scoped sharing that doesn't require you to call `merge` explicitely:  

```
with x' = &x, &y, &mut z {
   ...
}
```

You can choose to bind the second sharing pointer to a new variable or not, if you don't use it. The `&mut z` for is sugar for the current `frame_full_array` function.

## Local mutable variables 

We can go for a syntax like:

```
var x : U32.t = 0;
x1 = !x;
x := x1 + 1;
```

This could be elaborated in the backend to a specific map of local mutable variables. But if we elaborate it to a standard pointer resource, then we can do `with x' = &x { ... }` and allow permission manipulations on those local variables.





