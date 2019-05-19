Effects in F* are currently specified in two ways:

* Primitive effects are given WP-semantics directly
* WP semantics for an effect are derived from the semantics of an underlying computational monad (DM for free)

This note proposes a third way, a style of effect layering, obtained by combining aspects of the above two.

## Motivation: Error handling in Low*

Low\* code is compiled to C. C lacks an exception-handling mechanism. So, error handling code in Low\* is forced to handle errors manually. See, for example, https://github.com/project-everest/mitls-fstar/blob/master/src/tls/Negotiation.fst#L881

(The theory of another way of is being worked out in the DM for All project, but this note is (as yet) unrelated)



