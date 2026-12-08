# Rule examples

Try a direct pattern first. For syntax nested in a particular construct, add a relationship. Keep rules outside the checkout unless asked to retain them; for a small rule use the CLI directly:

```sh
ast-grep scan --inline-rules '
id: request-inside-try
language: TypeScript
rule:
  pattern: client.request($$$ARGS)
  inside:
    kind: try_statement
    stopBy: end
' src
```

This selects syntactic descendants of a `try_statement`, including its `catch` or `finally` clauses. It does not show that the call is in the protected block or reached at runtime. If that distinction matters, narrow the rule and confirm both kinds of location on a fixture.

For debugging, use `ast-grep run --lang ts --pattern 'client.request($$$ARGS)' --debug-query=ast` in a small scope. If a standalone query parses in a different context from source, specify a contextual pattern and select the target node. For reproducible matching, store a positive case and a near miss in temporary files and try the same invocation on them before searching the checkout.

References: [Pattern syntax](https://ast-grep.github.io/guide/pattern-syntax.html), [relational rules](https://ast-grep.github.io/guide/rule-config/relational-rule.html), and [CLI reference](https://ast-grep.github.io/reference/cli.html).
