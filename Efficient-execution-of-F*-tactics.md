Plan based on discussions with Nik and Jonathan (Redmond, 20/03/2017)

In the current incarnation of the tactic engine, user tactics are executed by embedding the application of tactics into the VC term and invoking the F* normalizer. Since in practice this strategy is often too slow, we would like to have a way of using compiled tactics (initially via OCaml, but in principle this could also be extended to F#), either pre-compiled (e.g. as a library of tactics) or compiled at the same time as the F* program which uses them and dynamically linked. Roughly, these are the implementation steps:

## 1. Persistent union-find
We can use a union-find to keep track of metavariable instantiations as part of tactic execution and revert them when a tactic fails. The current implementation of union-find in the F* compiler doesn't allow this to be shared between multiple goals in a proof state in a sound way. The first step would be to implement a persistent union-find (as described [here](https://www.lri.fr/~filliatr/ftp/publis/puf-wml07.pdf)). 

In order to allow the rest of the F* compiler to use this implementation, we would also need to have a second interface to it which duplicates the current one (which exposes methods for creating and rolling back transactions).

## 2. Extraction of user-defined effects
Since tactics are written in the `Tac` effect, a pre-requisite for extracting tactics is extraction of user-defined effects ([#886](https://github.com/FStarLang/FStar/issues/886)). This raises the question of how to extract code which combines primitive and user-defined effects (we can take join, but not reify the result), since we don't want to extract the model of primitive effects.

## 3. Pre-compiled tactics
Once tactics can be extracted, they can be compiled ahead of time into a `.cmxs`. A corresponding `.fsti` would expose the tactics to the user, but the actual code would be dynamically loaded when compiling the F* program which uses them. It is critical to make sure that the loaded compiled tactics behave in the same way as the original F* tactics.

When invoking a tactic, the user would have to specify if the tactic has been pre-compiled (e.g. `assert Phi by native t`).

## 4. Compiling and linking tactics at F* compile time
Taking this one step further, user tactics could be extracted, compiled and linked against as part of the F* compilation process. We don't want to do this for all tactics, since for small proof states, the overhead of doing so might be greater than the gains in speed over using the normalizer. The user could manually request a tactic to be compiled, if appropriate (again via a keyword such as `native`).

---

![](http://i.imgur.com/m3WYZW5.jpg)