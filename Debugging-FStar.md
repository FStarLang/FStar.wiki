This wiki page explains how to debug problems in F* itself or in the verification of your program.
For debugging problems in extracted code use the a normal OCaml, F#, or C debugger, depending on what you extract to.

# F# debugger

F* is written in a subset of F#, so you can use a normal F# debugger (e.g. in [VS](https://docs.microsoft.com/en-us/visualstudio/debugger/debugging-f-hash?view=vs-2017), [mono](https://www.mono-project.com/docs/debug+profile/debug/debugger/), [VSCode](https://github.com/ionide/DebugSample), ...) to debug problems in F* itself.

# Debug output

To turn on F* debug output pass the `--debug module_name` flag.

Additionally, the `--debug_level` option allows to specify how verbose and which informations should be output by F*. The basic levels are *Low*, *Medium*, *High* and *Extreme*.

Aside from this linear hierarchy you can have some more debugging information for some specific part of the compiler using arcane keycode which are found by reading directly in the compiler sources (`sed -e '/Binary/d' -e 's/.*Options.Other "\(\S*\)".*/\1/' <(git grep "Options.Othe") | sort | uniq` kind of does the trick) 

- ED : effect declaration and DM4F elaboration
- Encoding
- EQ
- ExplainRel
- Exports
- Extraction
- Gen
- Implicits
- LogTypes
- Norm
- Pat
- print_normalized_terms
- QuasiPattern
- Range
- RefEq
- Rel
- RelCheck
- Return
- Simplification
- SMTEncoding
- SMTQuery
- SMTEncodingReify -- prints the result of reification

# Debugging interactive-mode-specific issues

* Start Emacs, open your F* file (e.g. `test.fst`)
* Press `M-x fstar-toggle-debug`; notice the new, empty `*fstar-debug*` window
* Reproduce the error/crash/issue; queries and responses are logged to the `*fstar-debug*` window.
* Exit F* with C-c C-x, move to the `*fstar-debug*` window, and press `M-x fstar-write-transcript` and chose a name for the transcript (e.g. `test`); notice two new files, `test.in` and `test.out`. 
* Ensure that the bug is reproducible on the command line by running `fstar --ide test.fst < test.in`.  The output should match that found in `test.out`

You can now use extra debugging options and flags to figure out what the issue is, without replaying the bug steps by hand every time.

Tip: Flycheck and Eldoc tend to generate a lot of queries, which clutter the logs. If your bug isn't related to one of these two, turning them off helps. To do that, press `M-x flycheck-mode` and `M-x eldoc-mode`.