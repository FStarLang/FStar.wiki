# A list of recent changes that break backward compatibility

*Please list any other breaking changes you notice here*

* Pull request [#772](../../pull/772) introduces the following non-backward-compatible syntax changes:
  + `Modul (term)`  now becomes `Modul.(term)`
  + `Datacon.param` now becomes `Datacon?.param` (e.g. `Some.v` now becomes `Some?.v`)
  + `Effect.action` now becomes `Effect?.action`, similarly (and the same for `reflect`, etc.)
  + `is_Datacon` now becomes `Datacon?` (e.g. `is_Some` now becomes `Some?`)
  + Scopes are now honored in a more intuitive way: for instance, local opens and local definitions can be interleaved and shadow accordingly.
 
  As a consequence of these changes, `Namespace.ident` can now always be understood as `ident` belonging to module `Namespace` (i.e. `Namespace` is always a valid module name, not a data constructor or effect name) (except for module names or namespaces themselves)

* `ulib/ml/hyperheap` has been removed in favour of a unified implementation of `FStar_ST.ml` in `ulib/ml`. 
Targets which use `make -C ulib/ml hyperheap` will break. Use `make -C ulib/ml` and `ulib/ml/fstarlib.cmxa` instead of `ulib/ml/fstarlib-hyperheap.cmxa`.

* The assumed `Prims.qintro` and `Prims.ghost_lemma` have been removed.
Use instead the lemmas `FStar.Classical.forall_intro` and `FStar.Classical.ghost_lemma`, respectively, based on `FStar.Squash`.

* The command-line flag `--universes` has been removed; type checking using universes is now the default behavior.
Use `--stratified` to switch to the stratified type checker (but beware that it will be soon deprecated).
