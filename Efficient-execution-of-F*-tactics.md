Plan based on discussions with Nik and Jonathan (Redmond, 20/03/2017)

In the current incarnation of the tactic engine, user tactics are executed by embedding the application of tactics into the VC term and invoking the F* normalizer. Since in practice this strategy is often too slow, we would like to have a way of using compiled tactics (initially via OCaml, but in principle this could also be extended to F#), either pre-compiled (e.g. as a library of tactics) or compiled at the same time as the F* program which uses them and dynamically linked. Roughly, these are the implementation steps:

## 1. Persistent union-find
We can use a union-find to keep track of metavariable instantiations as part of tactic execution and revert them when a tactic fails. The current implementation of union-find in the F* compiler doesn't allow this to be shared between multiple goals in a proof state in a sound way. The first step would be to implement a persistent union-find (as described [here](https://www.lri.fr/~filliatr/ftp/publis/puf-wml07.pdf)). 

In order to allow the rest of the F* compiler to use this implementation, we would also need to have a second interface to it which duplicates the current one (which exposes methods for creating and rolling back transactions).

### Implementation status (2/6)
The persistent union-find has been implemented separately in both F# and OCaml. It also replaces the previous union-find in the rest of the compiler, via a [transactional interface](https://github.com/FStarLang/FStar/blob/c_fstar-build_unionfind/src/syntax/FStar.Syntax.Unionfind.fsi). The implementation passes all the regression tests, but there might be some questions left about performance. I've had trouble bootstrapping the compiler on my machine (VD), but it seems to work in CI. When testing a few examples, runtime seems similar to the old implementation, but I think it's possible array allocations are hogging the (limited) RAM on my machine. 

## 2. Extraction of user-defined effects
Since tactics are written in the `Tac` effect, a pre-requisite for extracting tactics is extraction of user-defined effects ([#886](https://github.com/FStarLang/FStar/issues/886)). This raises the question of how to extract code which combines primitive and user-defined effects (we can take join, but not reify the result), since we don't want to extract the model of primitive effects.
### Implementation status (2/6)
This is largely implemented and already [merged into master](https://github.com/FStarLang/FStar/pull/1011). One remaining issue is figuring out when a tactic is extractable, since we don't want to allow full generality (details [here](https://github.com/FStarLang/FStar/wiki/Compiling-tactics)).

## 3. Pre-compiled tactics
Once tactics can be extracted, they can be compiled ahead of time into a `.cmxs`. A corresponding `.fsti` would expose the tactics to the user, but the actual code would be dynamically loaded when compiling the F* program which uses them. It is critical to make sure that the loaded compiled tactics behave in the same way as the original F* tactics.

When invoking a tactic, the user would have to specify if the tactic has been pre-compiled (e.g. `assert Phi by native t`).
### Implementation status (2/6)
\[On branch [vdum_extract_dm4f_effects](https://github.com/FStarLang/FStar/tree/vdum_extract_dm4f_effects)\] We can compile extracted tactics and dynamically load the `.cmxs` using the `--load` option as a primitive step in the normalizer. At compile time, When verifying an F* module which uses a user-defined tactic, the tactic is first looked up in the list of dynamically loaded tactics. If it is found, its body is replaced with two declarations, one assuming the reified version of the tactic (reification occurs at tactic extraction time) and the other one replacing the original tactic's definition with a call to `TAC?.reflect`.

#### Remaining work
1. At tactic extraction time, automatically generate a call to `FStar.Native.register_tactic`, providing the appropriate embedding/de-embedding pairs. Currently we are manually adding a handwritten invocation to the extracted OCaml tactic.
2. Calling tactics from tactics; e.g. a user-defined tactic using a standard tactic (like `apply`, `exact`, etc.) or even another (possibly dynamically loaded) user-defined tactic. For standard library tactics, we could rely on their existing ML implementation (I've tried this but I've been having some technical problem, to do with the fact that these tactics are defined using the `tac` type in `FStar.Tactics.Basic`, used by the interpreter, but in user code, tactics are expected to have type `FStar.Tactics.tactic`. I'm not sure how to reconcile this). However, to support tactics calling user tactics, we would need a way to plug into the tactics interpreter when making calls to these tactics.


## 4. Compiling and linking tactics at F* compile time
Taking this one step further, user tactics could be extracted, compiled and linked against as part of the F* compilation process. We don't want to do this for all tactics, since for small proof states, the overhead of doing so might be greater than the gains in speed over using the normalizer. The user could manually request a tactic to be compiled, if appropriate (again via a keyword such as `native`).
### Implementation status (2/6)
Not yet started.


---

![](http://i.imgur.com/m3WYZW5.jpg)