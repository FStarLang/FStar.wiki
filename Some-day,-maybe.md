A bunch of F* engineering projects:

## ≤ 1 day of work

### Identifying and filtering warnings

Annotate each warning with an identifier.  Include the identifier in messages, and make it possible do disable specific warnings from the command line.  Add disabled-by-default warnings under `-Wall`.

### Make sure that the compiler's sources are editable with fstar-mode

Change the parser to accept `fs` and 

## A few days at most

### Add rich types for errors

Add a rich type for errors, and propagate that type into the interactive mode.  For example, instead of `Expected "int", got ""A" ^ "B"" of type "string"`, say `UnificationError ("Expected '%s', got '%s' of type '%s'", Code "int", Code "\"A\" ^ \"B\"")`.  This lets the IDE highlight the code snippets, for example.

## A few days at least

### Incorrect/partial term parsing

Enrich the parser with error states, and use these to do contextual completion, type-at-point info with partial terms, eldoc-style argument type suggestion, for indentation driven by F*-mode.

### Make F*'s interactive loop asynchronous

This would let you run info queries (type at point etc) while a long-running proof is in process.

### F*-reformat

Decide on a standard code layout format, and implement a tool to apply it consistently.

### Bug minimizer

https://github.com/FStarLang/FStar/issues/1151

