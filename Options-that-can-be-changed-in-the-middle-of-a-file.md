# How to set an option

An option can be set in three ways:

* From the command-line, e.g. `fstar.exe --initial_fuel 1`
* Within a `build-config` header: `options: --initial_fuel 1`
* Anywhere in a file: `#set-options "--initial_fuel 1"`

Although setting an option in the middle of a file with the `#set-options` pragma is allowed, not always this has the desired effect. For these options such directive seems to be silently ignored:

* `--eager_inference`
* `--lax`
* `--z3timeout`
