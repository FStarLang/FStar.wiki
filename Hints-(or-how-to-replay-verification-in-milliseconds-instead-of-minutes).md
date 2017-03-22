In order to speed up verification replay times, F* is capable of recording Z3 *unsat-cores*. Unsat-cores contain a minimal set of facts that allow Z3 to prove unsat. By pruning the context and just keeping the unsat-core, verification can be made much faster, because Z3 just doesn't consider irrelevant facts.

The mechanism works as follows:
- if the file type-checks, then `fstar --record_hints foo.fst` writes into `foo.fst.hints` an unsat-core for every proof obligation that was successfully verified;
- `fstar --use_hints foo.fst` first tries to use the hints (if any); if the hint does not result in a successful verification, then the verification condition is fed again to Z3, without any hints.

The two flags can be combined. A third flag, `--hint_info`, will tell you if the hints were successful or not. If the hints file is too stale, then it is time to regenerate it.

Hints only work with the OCaml-built F\*. F\* no longer tries to minimize the unsat-core, meaning that `--record_hints` is stable, i.e. if all the hints are succesful, then `--record_hints` is a no-op. Hints are compatible (to a certain extent) with interactive mode.

### When working in F* itself

Usually, `make OTHERFLAGS=--record_hints` is a good way to regenerate hints in the current directory. To regenerate all hints (it's good practice): `cd src && make utest OTHERFLAGS=--record_hints`

### When hints fail to replay
Sometimes hints don't replay. Life is tough. https://github.com/FStarLang/FStar/issues/900