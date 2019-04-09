Regions in F* and Low* are purely for specificational purposes only. Specifically:

* The `rid` type is erased at runtime

* The core type of references is defined in FStar.Monotonic.HyperStack:

```
private noeq
type mreference' (a:Type) (rel:preorder a) =
  | MkRef : frame:rid -> ref:Heap.mref a rel -> mreference' a rel
```

  And the core type of buffers is in LowStar.Monotonic.Buffer:

```
val mbuffer (a:Type0) (rrel rel:srel a) :Tot Type0
```

  Both of these types are extracted by F* and KreMLin to pointers in C, and a bit of Low* metatheory justifies this compilation strategy. 

  Logical refinements tie eacBoth of these are logica