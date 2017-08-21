**Note**: to create the package successfully you will need tools like
ocaml, opam, z3, make, git, [[Madoko|Compiling the tutorial using madoko]], LaTeX, and zip installed.

**Note**: no cross-platform compilation supported at the moment

0. Make sure you have installed all the dependencies to build
   F\* using the OCaml snapshot (cf. [INSTALL.md](https://github.com/FStarLang/FStar/blob/master/INSTALL.md#prerequisite-for-steps-2-and-3-working-ocaml-setup))
   and you are able to build F* in OCaml using:

        $ make -C src ocaml-fstar-ocaml

1. Make sure you have the Z3 binary from https://github.com/FStarLang/binaries/tree/master/z3-tested in your `$PATH` or
   in the `$FSTAR_HOME/bin` directory.
   Please make sure it's precisely this version!

        $ z3 --version

2. If this is a release make sure you're at the head of the release branch and that your git status is clean

3. Run the following commands:

        $ cd src/ocaml-output
        $ make package

4. Run the [testing of binary packages](https://github.com/FStarLang/FStar/blob/master/INSTALL.md#testing-a-binary-package)
