Theorem:    
(1), (2), (3), (4)

---------------------expression typing-------------------------- [T-Fix]

G |- let rec (simple^d: a: int{a>=0} -> Tot int) x = (if x = 0 the 1 else x + simple (x-1)) : Tot (a: int{a>=0} -> Tot int)

where Tot t = PURE t (fun p -> forall (x:t). p x)

(1)

---------kinding-----------

G |- a: int{a>=0} -> Tot int : Type

(2)

---------------------

G |- d : Tot (x:int -> Tot t')

(3)

-----------------------

a: int{a>=0} -> Tot int = y:int -> PURE t'' wp

(4)

--------------------------------------------

G, x:int, simple: (y:int -> PURE t'' (up_PURE (precedes (d y) (d x)) /\_PURE wp))
 |- if x = 0 the 1 else x + simple (x-1) : (PURE t'' wp[x/y])
