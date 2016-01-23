This feature is finished but hasn't been used extensively yet, so there may still be problems. Here's a rundown of information that should be useful:

- Pass the `--auto_deps` argument to `fstar.exe` to interpret `build-config` headers transitively.
- Pass the `--find_deps` argument to `fstar.exe` to interpret `build-config` headers transitively and display a list of dependencies associated with any source files passed to `fstar.exe`. 
  - The list is `\n` delimited and should be able to be used to generate dependencies for a `Makefile`.
  - Paths will be absolute and should be considered good for one use only.
- If F* doesn't have a file name associated with the input (may not always be the case in interactive mode), transitive dependency searching is disabled, as there's no contextual directory to search from. The old dependency behavior is used.
- Editor extensions are likely to require some updates to work with transitive dependencies:
  - Editors should pass an absolute path to a filename and add `--find_deps` in order to make use of transitive dependency scanning. This hasn't been tested yet, unfortunately; I don't have much experience with any of the editor plugins yet.
  - If the editor environment doesn't provide a filename (e.g. scratch buffer), then there's no transitive dependencies. I noticed that in Atom, the filename is `<input>`, so transitive dependencies would be unavailable in this case. If we need to support this case, I'd need to modify the include path searching to disregard the "." case when there's no filename available for the input.
- Note that this is a temporary implementation of transitive dependencies, intended to help out until we can get something that scans for dependencies without the need to name them in `build-config` headers (like `ocamldep`).