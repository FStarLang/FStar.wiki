The `fstar` executable takes an extra `--dep X` argument; when called in this mode, `fstar` runs a dependency analysis for every file passed on the command-line. The tool then outputs the transitive dependencies for each file, that is, the arguments you should give to `fstar` if you want to verify that file.

If `X` is `make`, then the output format is the classic Makefile format `target.fst: dependency1.fst … dependencyₙ.fst`. There may be multiple such lines if many files are passed on the command-line.

If `X` is `nubuild`, then the tool only outputs the dependencies for the last file passed. The list is newline ('\n') separated.

Things to know:
- you must pass the same `-I` flags to `fstar --dep` and to `fstar`;
- indeed, the tool relies on the filesystem; therefore, the files you work with must abide by the new naming convention, where `Foo.Bar.fst` MUST contain exactly one module directive `module Foo.Bar` at the beginning of the file, and vice-versa;
- 