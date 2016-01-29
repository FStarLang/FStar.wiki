The `fstar` executable takes an extra `--dep X` argument; when called in this mode, `fstar` builds a dependency graph for all the files listed on the command-line. It then dumps the graph in one of two formats.

If `X` is `make`, then the output format is the classic Makefile format `target.fst: dependency1.fst … dependencyₙ.fst`. There is one line per node in the dependency graph.

If `X` is `nubuild`, then the tool outputs a topologically-sorted, newline-separated list of all the files in the graph, that is, all the files passed on the command-line along with their dependencies.

Things to know:
- you must pass the same `-I` flags to `fstar --dep` and to `fstar`;
- indeed, the tool relies on the filesystem; therefore, the files you work with must abide by the new naming convention, where `Foo.Bar.fst` MUST contain exactly one module directive `module Foo.Bar` at the beginning of the file, and vice-versa;
- if there's exactly one file on the command-line, `fstar` prepends several `.fst` files to the file list; therefore, you will get extra lines in your Makefile-style output;
- the goal is to deprecate build-config and have a mode where:
  * fstardep is run by default so that you only ever specify one file on the command-line (e.g. when running in interactive mode, everything will work "out of the box")
  * with a special flag, you disable this behavior and pass all the transitive dependencies (useful when running `fstar` from a Makefile)
- currently the tool will identify projectors (e.g. `Some.v`) as module names, and will output warnings; we plan to fix this design flaw so that the warning no longer pops up
- files found in the current directory are printed as relative paths; files found in other include directories are printed as absolute paths; files passed on the command-line are printed as-is in the output.