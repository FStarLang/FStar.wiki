# F* NO LONGER SUPPORTS fsdoc (see https://github.com/FStarLang/FStar/pull/1939).


Reference issue https://github.com/FStarLang/FStar/issues/634

# Fsdoc overview
The F* compiler now supports ocamldoc-like generation of module documentation.

Fsdoc comments start with `(**` and have restrictions on where they can appear in a file:
* when an fsdoc comment is followed by an empty line, it is treated as a standalone comment; the contents of the comment will be directly written to the markdown output at the location where it appears
* otherwise, the fsdoc comment is attached to the following top-level declaration (most commonly, a `type`, `val`, `let`, or `module` declaration)
* fsdoc comments may appear in a few other places at a finer granularity than top-level declaration. This includes:
  1. Fields of a record type declaration: `type r = {(** field A *)a:int; (** field B *)b:bool;}`
  2. Variants of an algebraic type: `type t (a:Type0) = | (** Empty *) Nil | (** Constructor *) Cons: a -> t a -> t a`
  3. Individual declarations in a mutually-recursive bundle, e.g. `(** a is boring *) type a = int and (** b is cool *) b = bool`
* **It is a syntax error to place an fsdoc comment anywhere else in the file.**

# Keywords and advanced features

By default, all `val` and `type` declarations will be inlined in the documentation unless they are marked `private`, while `let` bindings are not documented by default. This behavior can be modified using keywords: in an fsdoc comment, any line that starts with `@` defines a keyword; use `\@` to start a line with an at sign.

| Keyword       | Argument    | Effect                           |
| ------------- |-------------| --------------------------------:|
| inline        | none        | inline the following declaration |
| omit          | none        | omit the following declaration   |
| summary       | description | `module` documentation summary   |

# Usage example

```ocaml
(**
Long description of module M
This is a *test module* to illustrate fsdoc syntax.

@summary Demo module for fsdoc
*)
module M

(** A sample sum type *)
type t =
| (**   1. case A *)
  A of int
| (**   2. case B *)
  B of bool

(**
---
Standalone markdown comment
---
*)

private type s = t * t

(** A record type *)
type rr = {
(** First field *)
  a: int;
(** Second field *)
  b: bool;
}

(** Comment on mutually recursive bundle *)
type
  a = | A | B of b * b
and
  (** specific comment on b *)
  b = | X | Y of a

(**
top-level let comment 
@inline
*)
let pos : Type0 = i:int{i>0}
```

# Using fsdoc
To generate the documentation for a set of modules, use ```fstar --doc a.fst b.fst ...```. One file will be written for each module declaration and written in the current directory, or the directory provided in the ```--odir``` argument.
The name of the produced files is ```<module name>.md``` (and thus may not correspond to the input file name). In addition, an index file ```index.md``` is generated with the list of documented modules.