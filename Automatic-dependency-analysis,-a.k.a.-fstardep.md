The `fstar` executable takes an extra `--dep X` argument; when called in this mode, `fstar` runs a dependency analysis for every file passed on the command-line. The tool then outputs the transitive dependencies for each file, that is, the arguments you should give to `fstar` if you want to verify that file.

If `X` is `make`, then the output format is the classic Makefile format `target.fst: dependency1.fst … dependencyₙ.fst`. There may be multiple such lines if many files are passed on the command-line.

If `X` is `nubuild`, then the tool outputs a topologically-sorted, newline-separated list of all the files in the dependency graph (one graph for all the files passed on the command-line).

Things to know:
- you must pass the same `-I` flags to `fstar --dep` and to `fstar`;
- indeed, the tool relies on the filesystem; therefore, the files you work with must abide by the new naming convention, where `Foo.Bar.fst` MUST contain exactly one module directive `module Foo.Bar` at the beginning of the file, and vice-versa;
- if there's exactly one file on the command-line, `fstar` prepends several `.fst` files to the file list; therefore, you will get extra lines in your Makefile-style output;
- the goal is to deprecate build-config and have a mode where:
  * fstardep is run by default so that you only ever specify one file on the command-line (e.g. when running in interactive mode, everything will work "out of the box")
  * with a special flag, you disable this behavior and pass all the transitive dependencies (useful when running `fstar` from a Makefile)
- currently the tool will identify projectors (e.g. `Some.v`) as module names, and will output warnings; we plan to fix this design flaw so that the warning no longer pops up.