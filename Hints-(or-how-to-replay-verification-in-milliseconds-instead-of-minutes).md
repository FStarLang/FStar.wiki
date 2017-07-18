In order to speed up verification replay times, F* is capable of recording Z3 *unsat-cores*. Unsat-cores contain a minimal set of facts that allow Z3 to prove unsat. By pruning the context and just keeping the unsat-core, verification can be made much faster, because Z3 just doesn't consider irrelevant facts.

The mechanism works as follows:
- if the file type-checks, then `fstar --record_hints foo.fst` writes into `foo.fst.hints` an unsat-core for every proof obligation that was successfully verified;
- `fstar --use_hints foo.fst` first tries to use the hints (if any); if the hint does not result in a successful verification, then the verification condition is fed again to Z3, without any hints.

The two flags can be combined. A third flag, `--hint_info`, will tell you if the hints were successful or not. If the hints file is too stale, then it is time to regenerate it.

Hints only work with the OCaml-built F\*. F\* no longer tries to minimize the unsat-core, meaning that `--record_hints` is stable, i.e. if all the hints are succesful, then `--record_hints` is a no-op.

### Using hints in interactive mode

I use, in my `~/.emacs`:

```
(setq fstar-subp-prover-args (lambda () `(
  "--use_hints" "--record_hints"
)))
```

The other technique is to have your Makefile generate the F\* flags for you and use that to fill `fstar-subp-prover-args`, see https://github.com/mitls/mitls-fstar/#configuring-emacs-mode for examples.

However, as of 20170718, it looks like F\* can only *read* hints in interactive mode, not write them. So, remember to refresh hints from the command-line once in a while.

### When working in F* itself

Usually, `make OTHERFLAGS=--record_hints` is a good way to regenerate hints in the current directory. To regenerate all hints (it's good practice): `cd src && make utest OTHERFLAGS=--record_hints`

### Achieving robust & resilient verification using hints

Having successful hint replay is a *prerequisite* to ensure that your file will continue to verify in the face of changes to F\* and Z3. To check the health of a given file, make sure you record hints, then run F\* again, passing it `--use_hints --hint_info`. If you get a message along the lines of:

```
(.\Signature.fst(288,0-299,10)) Query-stats (Signature.gen, 8)  failed (with hint) in 258 milliseconds with fuel 0 and ifuel 1 and rlimit 21786240 statistics={mk-bool-var=9890 assert-lower=26 del-clause=7350 lazy-quant-instantiations=30 eq-adapter=2 assert-upper=23 num-checks=1 conflicts=62 binary-propagations=357 propagations=5871 decisions=4812 datatype-occurs-check=9 rlimit-count=176608 missed-quant-instantiations=7 fixed-eqs=1 quant-instantiations=3993 mk-clause=9764 minimized-lits=17 memory=9.99 max-generation=11 reason-unknown="(incomplete quantifiers)" pivots=40 time=0.10 num-allocs=3523708 datatype-accessor-ax=2 max-memory=10.19 final-checks=3 added-eqs=7517}
```

then your proof is not robust and may start failing at any time. Debugging this is a manual process that, currently, involves a lot of trial and error. The steps are, roughly:
- do a binary search on the post-condition to figure out which sub-term of the post-condition cannot be replayed, e.g. if you find that turning `(ensures (a /\ b))` into `(ensures a)` makes the hint replayable, then you need to provide a better proof for `b`
- once `b` has been identified, call extra lemmas to provide intermediary proof steps.

Generally speaking, a hint that fails to replay indicates some poorly-understood triggering behavior. At this stage, [[Profiling Z3 queries]] is what you need.

Analyzing one file manually is fine, but analyzing the build logs for an entire project is better done with a tool. One can use `query-stats.py`, located in the `.scripts` directory of F\*. Some sample invocations:

```bash
# List all hints that failed to replay
    $FSTAR_HOME/.scripts/query-stats.py -f my_log_file \
      -n all --filter=fstar_usedhints=+ \
      --filter=fstar_tag=-
# List the 10 queries that took the longest time to verify along with some statistics
    $FSTAR_HOME/.scripts/query-stats.py -f my_log_file \
      -c -g -n 10
```
https://github.com/FStarLang/FStar/issues/900 may contain some useful discussion