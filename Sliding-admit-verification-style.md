When faced with a big function with a difficult post condition that itself may make multiple calls to other functions with pre-conditions the following is a somewhat interactive way to make incremental progress:

```
val difficult_function: input -> o:output{conjunct1 i o /\ conjunct2 io}

let difficult_function i =
  let t1 = function1 i in
  let t2 = function2 i t1 in
  ...

  let o = tn in
  o
```