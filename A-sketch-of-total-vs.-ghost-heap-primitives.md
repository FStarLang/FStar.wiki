```
A minimalistic Heap interface:

FStar.Heap:

   type heap
   type ref : Type -> Type
   val addr : eqtype
   val addr_of: ref a -> addr
   
   val sel    : heap -> ref a -> GTot a
   val sel_tot: h:heap -> r:ref a{h `contains` r} -> a
      --   Lemma: forall h r{h `contains` r}. sel_tot h r = sel h r

   val upd    : h:heap -> r:ref a{h `contains` r} -> v:a -> heap

   val modifies: set addr -> heap -> heap -> Type
   val fresh: set addr -> heap -> heap -> Type

--------------------------------------------------------------------------------
Implementing the stateful actions:

FStar.ST

    new_effect STATE ... { }

    //ST effect, + get action

    private val get_priv : unit -> ST heap (... )
    private val get : unit -> ST (erased heap) (... )

    val read: r:ref a -> ST a (requires (fun h -> h `contains` r)) (ensures (fun h v h' -> h=h' /\ v=sel_tot h r))
    let read ... = using sel_tot

    val (!): r:ref a -> ST a (requires (fun h -> True)) (ensures (fun h v h' -> h=h' /\ v=sel h r))
    let (!) r =
         ST.recall r;
         read r

    val (:=) : r:ref a -> v:a -> ST unit (requires (fun h -> True)) (fun h0 _ h1 -> modifies {addr r} h0 h1 /\ sel h1 r = v)
    let (:=) r v =
         ST.recall r;
         let h = get_priv () in
         put (upd h r v)

---------
Trying to see how it would look with indexed monotonicity:

 recall : r:ref a -> ST reifiable unit (requires (fun h -> True)) (ensures (fun h _ h' -> h=h' /\ (~reifiable ==> h `contains` r)))

 val (!): r:ref a -> ST reifiable a
     (requires (fun h -> reifiable ==> h `contains` r))
     (ensures (fun h v h' -> h=h' /\ v=sel h r))
```