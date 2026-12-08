---
name: ast-grep
description: Investigate source code with ast-grep when syntax matters, such as finding calls with particular arguments, matching declarations across formatting changes, or locating code within a specific construct. Prefer ordinary text search for literal strings, docs, config keys, and initial file discovery.
---

# Structural code investigation

1. Start with the requested directory and language. Open one representative source file to confirm the actual syntax and select a positive example plus a near miss. A literal `rg` search can cheaply locate those examples or establish a text-search baseline.
2. Check `ast-grep --version`. If it is unavailable, use `rg` and source inspection; do not install dependencies as part of an unrelated investigation.
3. Run the smallest structural pattern that expresses the question. Use an explicit language and single-quote the pattern so the shell does not expand metavariables. For example, `ast-grep run --lang ts --pattern 'client.request($METHOD, $URL, $OPTIONS)' src` selects a three-argument TypeScript call. `$NAME` matches one node; `$$$NAME` matches a sequence. Use an inline or temporary YAML rule for enclosing or excluding syntax. See [rule examples](references/rules.md) if a pattern is not enough.
4. Check the match and the near miss before widening scope. If results are unexpectedly empty, verify the language, compare against plain text, and inspect how the pattern parses with `--debug-query=ast`. Look for excluded file paths before claiming absence. Avoid scanning generated, vendor, or build outputs unless they are relevant.
5. Read matching lines in context. Syntax matches alone do not prove a binding, call graph, data flow, or runtime behavior. Report `path:line` evidence, the searched scope, and any limits that change the conclusion.

Searches are read-only by default. Do not use rewrite or update flags unless the user asked for edits. Never upload repository snippets to a web playground without permission.
