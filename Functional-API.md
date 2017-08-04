In addition to the shorthand API, there is a more verbose functional API. Many of these functions themselves are one-to-one wrappers around the parser class constructors, though some (such as 'plus') implement combinations of these parsers to perform their function.
 
* `plus(p)` returns a tuple of 1+ matches of `p`
* `star(p)` returns a tuple of 0+ matches of `p`
* `opt(p)` functional name for `~p` (optional)
* `lit(c)` returns parser to match a token with the first attribute string equal to c.
* `seq(p, q)` returns Concatenation parser of left and right. 
* `alt(p, q)` returns Alternate parser of left and right. 
* `rec()` returns a Recurrence parser (with `.parser` attribute to set recurrent parser)
* `red(p, f)` returns a Reduction parser mapping result of parser `p` to result of `f(p)`
* `least(p, n)` returns a bounded Kleene star parser of minimum length `n`
* `arr(p, n)` returns an array of `p` of length `n`