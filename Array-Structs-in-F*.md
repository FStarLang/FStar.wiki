## Motivation

The C language allows the definition of flat data structure composed of nested struts and arrays. These flat data structures are used everywhere in systems programming, as their size can be computed at compile time and they can 
be statically or stack-allocated. In the following, we will refer to these data structures as arraystructs.

Low* v2 does not offer the feature of defining and storing arraystruct in memory. This has led in Low* application to a painful design pattern of emulating an arraystruct with a flat buffer of bytes and a lot of accessor functions for each field or cell of the arraystruct. 

The reason why the arraystruct feature could not be added to Low* v2 is that Low* v2 only allows types in universe 0 to be stored in memory as a legacy of how the memory model was designed at the time. One of the downsides of this universe restriction is that we cannot store inductive types inside a memory reference. But the catch is that arraystruct are inherently recursive in their nature, and need an inductive datatype to be modeled in F* (or any proof assistant). A [workaround experiment](https://github.com/FStarLang/FStar/blob/master/ulib/legacy/FStar.Pointer.Base.fsti) was attempted in August 2017 by Tahina, but never caught on because the workaround is based on restricting what you can store in your arraystruct so that the description can fit in universe 0.

Now that Steel is around, this universe-0 restriction is gone from the memory model and we can store higher-universe values in the memory. Hence another attempt at arraystructs! The file corresponding to this new attempt is here : https://github.com/FStarLang/FStar/blob/denismerigoux_pcm/ulib/experimental/Steel.PCM.ArrayStruct.fst.

## Descriptors

We have to describe first the shape of the arraystructs that will be stored in memory. For that, we set up an inductive datatype (note the higher universe for the resulting type) : 

```fstar
noeq type array_struct_descriptor : Type u#(a+1) =
  | Base: a: Type u#a -> pcm: pcm a -> array_struct_descriptor
  | Array: cell_descriptor:array_struct_descriptor u#a -> len:usize -> array_struct_descriptor
  | Struct: field_descriptors: (field_id ^-> option (array_struct_descriptor u#a)) ->
    array_struct_descriptor
```

The base case of the datatype corresponds to the case where you want to store a single value in the arraystruct. The type `a` is instrumented with a PCM, as everything that is stored in the Steel memory. The `Array` (homogeneous) and `Struct` cases are recursive, and store smaller descriptors for what is inside the array cells or struct fields.

From an arraystruct descriptor, we can derive the type of the values corresponding to that descriptor: 
```fstar
let rec array_struct_type (descriptor: array_struct_descriptor u#a) : Tot (Type u#a) (decreases descriptor) =
  match descriptor with
  | Base a pcm -> a
  | Array descriptor' len ->
    let typ' = array_struct_type descriptor' in
    Seq.lseq u#a typ' (v_usize len)
  | Struct field_descriptors ->
    DepMap.t field_id (struct_field_type field_descriptors array_struct_type)
```

An array is modeled as an `Seq.lseq`, while a struct is modeled as a dependent map. `struct_field_type` is a helper function that assigns the `unit` type to fields where the descriptor is `None`.

Then, what we store in memory is the combination of the descriptor and the value.

```fstar
noeq type array_struct : Type u#(a+1) =
  | ArrayStruct:
    descriptor: array_struct_descriptor u#a ->
    value:(array_struct_type  descriptor) -> array_struct
```

## Arraystruct pointwise PCM

The next step is to define what would be the PCM corresponding to the `array_struct` type. There are multiple ways to do this, and it would be ultimately up to you to craft your own `composable` and `op` to fit your intentions about how you want to split your array-structs between chunks of memories owned by different threads.

We're going to present first a simple pointwise PCM, which treats uniformly the whole data structure. Here's the composable operation:

```fstar
let rec composable_array_struct' (s0 s1: array_struct u#a) : Tot prop (decreases s0.descriptor) =
  match s0.descriptor, s1.descriptor with
  | Base a0 pcm0, Base a1 pcm1 ->
    a0 == a1 /\ pcm0 == pcm1 /\
    composable pcm0 s0.value s1.value
  | Array descriptor0 len0, Array descriptor1 len1 ->
    descriptor0 == descriptor1 /\ len0 == len1 /\
    begin forall (i:nat{i < v_usize len0}).
      {:pattern (array_cell_sub_array_struct s0 i) \/ (array_cell_sub_array_struct s1 i)}
       composable_array_struct'
         (array_cell_sub_array_struct s0 i)
         (array_cell_sub_array_struct s1 i)
    end
  | Struct field_descriptors0, Struct field_descriptors1 ->
    field_descriptors0 == field_descriptors1 /\
    begin forall (field: field_id{Some? (field_descriptors0 field)}).
      {:pattern (struct_field_sub_array_struct s0 field) \/ (struct_field_sub_array_struct s1 field)}
      composable_array_struct'
        (struct_field_sub_array_struct s0 field)
        (struct_field_sub_array_struct s1 field)
    end
  | _ -> False
```

```array_cell_sub_array_struct``` and ```struct_field_sub_array_struct s0 field``` are helper functions that let us build the sub-arraystructs that corresponds to an array cell of a struct field stored inside the parent arraystruct.

Here is the compose function:
```fstar
let rec compose_array_struct
  (s0 : array_struct u#a)
  (s1: array_struct u#a{s0 `composable_array_struct` s1})
    : Tot (s':array_struct u#a{s'.descriptor == s0.descriptor})
      (decreases s0.descriptor)
  =

  match s0.descriptor, s1.descriptor with
  | Base a0 pcm0, Base a1 pcm1 ->
    ArrayStruct s0.descriptor (op pcm0 s0.value s1.value)
  | Array descriptor0 len0, Array descriptor1 len1 ->
    let new_val : Seq.lseq u#a (array_struct_type u#a descriptor0) (v_usize len0) =
      Seq.init (v_usize len0) (fun i ->
        let new_sub_array_struct : array_struct u#a =
          compose_array_struct
            (array_cell_sub_array_struct s0 i)
            (array_cell_sub_array_struct s1 i)
        in
        let cell_val : array_struct_type u#a descriptor0 = new_sub_array_struct.value in
        cell_val
      )
    in
    ArrayStruct s0.descriptor new_val
  | Struct field_descriptors0, Struct field_descriptors1 ->
    let aux (field: field_id) : Tot (struct_field_type field_descriptors0 field) =
      match field_descriptors0 field, field_descriptors1 field with
      | None, None ->
        Univ.raise_val u#0 u#a ()
      | Some sub_descriptor0, Some sub_descriptor1 ->
        let new_sub_array_struct : array_struct u#a =
          compose_array_struct
            (struct_field_sub_array_struct s0 field)
            (struct_field_sub_array_struct s1 field)
        in
        let cell_val : struct_field_type u#a field_descriptors0 field =
          new_sub_array_struct.value
        in
        cell_val
    in
    struct_field_type_unroll_lemma_aux u#a field_descriptors0;
    let new_val : array_struct_type u#a s0.descriptor =
      DepMap.create #_ #(struct_field_type field_descriptors0) aux
    in
    ArrayStruct s0.descriptor new_val
```

This should satisfy the PCM lemmas of partial commutativity, associativity and unit composition.

## Other arraystruct PCMs 

Pointwise is only one way to define a PCM other arraystruct, and it might be one that is not very useful. Indeed, what we would want to do is to "split" a structure so that one of its fields is owned by a thread while the rest is owned by another thread. Similarly, we want to be able to split an array into two halves.

The solution would then to build some kind of "arraystruct PCM factory" where you provide two PCMs for the array and struct case, that specify how you allow structs and arrays to be split and composed.

That would also ease the proof effort, which is already considerable in the pointwise case because of the various recursive lemmas and functions.