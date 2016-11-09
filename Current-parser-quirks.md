This page list examples of programs which are currently (as of 11/09/2016, commit 0d2de1ca17b388a762e61f2cef8734a5c16905ca) accepted by the FStar compiler or the parser but with non clear semantic.

# Accepted by FStar

````
let f ((x : unit) : int) = x
````
The inner unit ascription is dropped.

````
type bidule = | Bidule : int -> bidule
let f ((Bidule x): bidule{x = 5}) = x
````
The refinement is dropped.


# Rejected by FStar but accepted by the parser

````let g = let Some (f x) = () in () ````
