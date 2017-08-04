There is a simple regex tokenizer defined in `derp.tokenizer`, which provides the foundation for providing tokens to a `derp` parser. The tokenizer provides the following features:

1. Dispatch system to handle regex patterns, ordered by priority
1. Context dictionary passed to handlers (useful for implementing Python indent tokens)
1. Tracking of line number and column number
1. Easy definition of keywords IDs

In all, it is a simple tokenizer, but sufficiently powerful for most immediate use cases.