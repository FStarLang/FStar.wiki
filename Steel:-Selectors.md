Steel Semantics are based on Concurrent Separation Logic with refinements, expressed in the standard requires and ensures clauses. A typical Steel function signature looks like the following
```fstar
val f (#a:Type) (r:ref a) : Steel unit
  (ptr r)                                     // We expect the separation logic assertion ptr r
  (fun _ -> ptr r)                            // After execution, we provide the separation logic assertion ptr r
  (requires fun h -> get_ref h r == 1)        // Pre- and postconditions refine the separation logic assertions
  (ensures fun h0 _ h1 -> get_ref h1 r == 2)
```