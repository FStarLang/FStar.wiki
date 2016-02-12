As of 02/12/2016, the only legitimate usage of an `.fsti` file is to indicate a series of definitions that will be automatically assumed by F*; a `.fsti` file generates no code at extraction-time. You have to provide, say, an OCaml implementation of the specified interface. For instance, `FStar.IO.fsti` generates no code; we provide an OCaml-specific implementation of it in `lib/ml/FStar_IO.ml`.

Some modules are written as `.fst`'s; however, they are meant to be replaced at extraction-time by more efficient implementations. For these modules, you have to pass the `--no-extract` flag to make sure no code is generated at extraction-time. For instance, `FStar.List.fst` is replaced by Batteries' more efficient functions at extraction-time.

In the specific case of F*'s standard library, the following modules are implemented as `.fst`'s but then realized: `All Heap List Set`. Furthermore, for convenience, we provide a single `.cmxa` for all the realized modules. Therefore, in your `Makefile`, you should do:

```
STDLIB_REALIZED=All Heap List Set
FSTARFLAGS=--codegen OCaml $(addprefix --no-extract,$(STDLIB_REALIZED))

all: $(FSTFILES)
  $(FSTAR) $(FSTARFLAGS) $^
  $(MAKE) -C $(FSTAR_HOME)/lib/ml
  $(OCAML) $(FSTAR_HOME)/lib/ml/fstarlib.cmxa $(FSTFILES:.fst=.ml)
```

If you need to build and verify against hyperheaps, the recursive make invocation should be:

```
  $(MAKE) -C $(FSTAR_HOME)/lib/ml hyperheap PRIMS=native_int/prims.ml INCLUDES="-I native_int/"
```
