### Aymeric's notes from this morning's meeting

A summary of this morning's discussion.

To design a Steel memory model compatible with C extraction, we are trying to strike a balance between:
* Expressiveness: The memory model should not restrict the expressiveness of the Steel separation logic. For instance, considering arrays, a user should be able to define/use arrays with custom PCMs, monotonicity, frozen prefixes, ...
* Genericity: We do not want to multiply libraries and duplicate code. For instance, considering pointers, we should have a unique user-facing abstraction that encapsulates both standard C pointers and field pointers.
* Simplicity of the extraction: The memory model must be compatible with KreMLin's pattern-matching based extraction. To get there, a metaprogramming preprocessing phase (ideally, through normalization) is possible. Furthermore, the memory model must remain close enough to C to make a meta-argument about the soundness of the extraction.


- Proposed plan of action:

For now, we want to focus on expressiveness, and gaining experience modeling different C idioms in Steel. In particular, try to model different versions of arrays, structs, and unions.
We restrict ourselves to structured programming, in particular, preventing pointer arithmetic on struct fields/unions.
While experimenting, John will draft a wiki page with the pros and cons of different approaches.
Once we have models we are happy with, we will think about genericity, possibly building upon Denis' preliminary work using a pointer typeclass.

In addition to standard C idioms, it might also be useful to generalize examples/steel/Selectors.PtrLList to lists of arbitrary vprops. It could help with understanding how to do arrays of structs, structs of arrays, ...


- Additional comments on the current proposal for Steel.Array:

Tahina's proposed design relies on a sequence of references.
This gives us a basis for C-like arrays, but could lead to several issues.
First, it is unclear how this model would be compatible with user-defined PCMs on the full array (needed for monotonic/frozen-prefix arrays for instance).
Second, this model is a bit further from the C standard, which leads to a more hand-wavy extraction soundness argument.
An alternative previously proposed by Jonathan and Denis (in the context of structs, but it should be applicable to arrays) was to instead use a reference to a sequence, and to rely on fictional separation logic to model subarray permissions.

In addition to the aforementioned issues, specifying adjacency in the current library is problematic.
Low* allowed to take a sub-buffer of a live buffer. In Steel's separation logic, doing this soundly relies on a split into two different arrays. To later merge subarrays into the original array, we need to keep track of the compatibility/adjacency of the subarrays. Currently, our model either allows to:
* Have split return two new arrays a1, a2 and a pure predicate relating them to the original array (Steel.Array library).
  This is not C-idiomatic, as a1 corresponds to the same pointer as the original array; we'd only like to return the new array a2 by performing pointer arithmetic.
* Return only the pointer to the subarray, with a stateful predicate about adjacency operating on the array selectors (Steel.ArrayPtr library). Relying on a stateful predicate seems overkill, and would induce extra reasoning.
Combining the best of both worlds currently is an open question.

