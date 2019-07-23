## Table of Contents ##

  * [Confusing error message](#confusing-error-message)
  * [Which editor should I use?](#which-editor)
  * [Include non-standard libraries when using fstar-mode](#include-libraries)
  * [Error message: two types differ but the same in the error message?](#equal-types-different)
  * [Error message: complaining about `projectee`'s.](#projectee-error)
  * [Error message: inconsistent OCaml object files?](#inconsistent-ocaml-files)
  * [My pattern-match on a pair won't type-check!](#error-pairs)
  * [Subtyping check failed](#subtyping-check-failed)
  * [Inconsistent implicit argument annotation on argument x](#inconsistent-implicit)
  * [What do these symbols mean?](#symbol-meaning)

[fstar-mode]: https://github.com/FStarLang/fstar-mode.el

<a name="confusing-error-message"></a>
### FStar gives me a confusing error message. What can I do? 

This will happen quite often. Don't PANIC. Often making sure that you re-compiled `fstar` after a pull will help.

Here is a, not necessarily representative example:
```
$ fstar <some-fst-file>
E:\FStar\bin\..\ulib\prims.fst(628,14-628,14) : Error
Syntax error: Failure("unexpected char")
```

See also other [Error message: ...](#table-of-content) in table of content.

<a name="which-editor"></a>
### Which editor should I use? 

It is up to you, see [[Editor-support-for-F*]], but currently [fstar-mode] is the most actively developed.

<a name="include-libraries"></a>
### How can I include non-standard libraries when using fstar-mode?

Add the following line to your `.emacs`.

```
(setq fstar-subp-prover-args '("--include" "<your-path>"))
```

See [fstar-mode](https://github.com/FStarLang/fstar-mode.el/blob/master/README.md#include-non-standard-libraries-when-using-fstar-mode) for more information.

<a name="fstar-mode-error"></a>
### fstar-mode gives error message "F*: subprocess exited". What shall I do?

The first thing to try is to look in your \*Messages\* buffer in emacs for error messages.

You might also try running `fstar <file-name>` in a terminal to see whether you get a more meaningful error message.

<a name="equal-types-different"></a>
### How to debug an error message complaining about two types being different that look the same in the error message?

E.g. `Expected type "(Prims.list entry)"; got type "(Prims.list entry)"`

Use `--print_universes` and `--print_implicits` options to see hidden differences.

<a name="projectee-error"></a>
### I get an error complaining about `projectee`'s. What should I do?

This is a temporary workaround. Please remove this QaA entry once it is no longer needed.

```
Expected expression of type "(Module.entry (Module.property(Module.Entry.elem1 projectee)))";
got expression "elem2" of type "(Module.entry (Module.property elem1))"
```

You can use " --__temp_no_proj Module" to disable the creation of `projectee`'s. 

<a name="inconsistent-ocaml-files"><a/>
### What to do about inconsistent OCaml object files?

Sometimes OCaml files are inconsistent and need to be deleted, here is an example with its specific solution: 

```
Error: Files FStar_Mul.cmx and ./prims.cmx
       make inconsistent assumptions over interface Prims
```

run `make -C ulib/ml clean` in the F* main directory.

<a name="error-pairs"></a>
### My pattern-match on a pair won't type-check!

This doesn't work because of a bug (#682)

```F#
val map2:
  n:nat ->
  f:('a -> 'b -> Tot 'c) ->
  l1:vec 'a n ->
  l2:vec 'b n ->
  Tot (vec 'c n)
let rec map2 n f l1 l2 =
  match l1, l2 with
  | Cons hd1 n1 tl1, Cons hd2 n2 tl2 ->
      Cons (f hd1 hd2) n2 (map2 n2 f tl1 tl2)
  | Nil, Nil ->
      Nil
```

Instead, do:

```F#
val map2:
  n:nat ->
  f:('a -> 'b -> Tot 'c) ->
  l1:vec 'a n ->
  l2:vec 'b n ->
  Tot (vec 'c n)
let rec map2 n f l1 l2 =
  match l1 with
  | Cons hd1 n1 tl1 ->
      begin match l2 with
      | Cons hd2 n2 tl2 ->
          Cons (f hd1 hd2) n2 (map2 n2 f tl1 tl2)
      end
  | Nil ->
      begin match l2 with
      | Nil ->
          Nil
      end
```

<a name="subtyping-check-failed"></a>
### Subtyping check failed

As an example, let us say you wrote this code:

```F#
let foo (x : (nat * int)) : (int * int) = x
```

As of now, this will not type check, but instead fail with:
```
Subtyping check failed; expected type int * int; got type nat * int
```

Shouldn't `(nat * int)` be a subtype of `(int * int)`?!

This is related to a long standing open issue (see https://github.com/FStarLang/FStar/issues/65).
In short, subtyping for product types (i.e., tuples) and other inductive types, is a slippery slope for dependent type theories in general.

However, there usually exist simple and easy workarounds for this. For example, an easy workaround for our specific example here is:

```F#
let foo (x : (nat * int)) : (int * int) = (fst x, snd x)
```

<a name="inconsistent-implicit"></a>
### Inconsistent implicit argument annotation on argument x

Mixing OCaml-style type variables (`'a`) and implicit arguments is brittle. The best is to avoid mixing them, unless source compatibility with OCaml is required. 

Results vary and are not very predictable. For instance, this doesn't type check

```F#
val f: #u:unit -> x:'a -> Tot unit
let f #u x = ()
```

whereas it type checks swapping the order of arguments

```F#
val f: x:'a -> #u:unit -> Tot unit
let f x #u = ()
```

<a name="symbol-meaning"></a>
### What do these symbols mean?

While the [F* symbols reference](https://github.com/FStarLang/FStar/wiki/F%2A-symbols-reference) is incomplete, for most commonly used symbols, a short description exists there.