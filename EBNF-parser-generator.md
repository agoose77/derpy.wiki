A simple grammar for an EBNF-like syntax is defined in `grammars.ebnf`. This can be used to generate Python parser source code from a given EBNF specification.

The EBNF meta-grammar targets the Python grammar specification, which deviates from other variants of EBNF. It is a simple task to modify the meta-grammar to suit another grammar.

Here is an example EBNF grammar
```ebnf
decorator: '@' NAME
decorators: decorator+
```

which would produce the following derp parser source
```python
from derp.grammar import Grammar
from derp.parsers import lit

e = Grammar('EBNF')
e.decorator = lit('@') & lit('ID')
e.decorators = e.decorator[1:]
e.ensure_parsers_defined()
```

The latter call to `ensure_parsers_defined()` is used to freeze the grammar, and ensure that all rules are valid (defined).

The parser generator can be found in `grammars.ebnf.generate`, with the command line routine defined in `tools.generate_ebnf`, or available from the command line under the alias `ebnf_to_parser`. It first parses the EBNF syntax, and builds an AST. The AST is then visited and the corresponding Python source code generated