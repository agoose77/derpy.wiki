Each parser derives from the `OperatorMixin` base class, which implements a shorthand infix / postfix API.
Operator overloading (infix / prefix operators `>>`, `~`, `&`, `|`, and getitem `[...]`) makes the process of writing a grammar less verbose, and simpler to read.

`p` represents a parser (e.g `s` in the above example)
* `p[...]` Analogous to the regex Kleene star `*` (0 or more)
* `p[1:]` Analogous to the regex Kleene plus `+` (1 or more)
* `p[n]` Array of `p` of length `n`
* `p[n:]` Variable length array of `p` of minimum length `n`
* `~p` Optional
* `p >> f` Reduction (call f with result of parser)
* `p | q` Alternative (logical or)
* `p & q` Concatenate (logical and)