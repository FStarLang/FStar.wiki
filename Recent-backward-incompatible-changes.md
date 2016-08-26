# A list of recent changes that break backward compatibility

*Please list any other breaking changes you notice here*

* `ulib/ml/hyperheap` has been removed in favour of a unified implementation of `FStar_ST.ml` in `ulib/ml`. 
Targets which use `make -C ulib/ml hyperheap` will break. Use `make -C ulib/ml` and `ulib/ml/fstarlib.cmxa` instead of `ulib/ml/fstarlib-hyperheap.cmxa`.

* The assumed `Prims.qintro` and `Prims.ghost_lemma` have been removed.
Use instead the lemmas `FStar.Classical.forall_intro` and `FStar.Classical.ghost_lemma`, respectively, based on `FStar.Squash`.

* The command-line flag `--universes` has been removed; type checking using universes is now the default behavior.
Use `--stratified` to switch to the stratified type checker (but beware that it will be soon deprecated).
