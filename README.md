# ast-grep for Codex

A small Codex skill for syntax-aware, read-only code investigations. It uses `ast-grep` for questions about code shape and keeps `rg` for literal search and file discovery.

## Install

1. Install the CLI with `brew install ast-grep` on macOS, or use another [official installation method](https://ast-grep.github.io/guide/quick-start.html#installation). Verify with `ast-grep --version`.
2. In Codex, try `$skill-installer Install https://github.com/oviava/ast-grep-codex/tree/main/skills/ast-grep`. No Claude marketplace setup is needed.
3. In a new Codex turn, try: `$ast-grep Find client.request calls with three arguments in src. Show paths and line numbers.`

The skill is manual-only. Invoke it with `$ast-grep`; Codex will not select it automatically.

If you already cloned this repo, you can install the skill without fetching it again. From the repository root:

```sh
root="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$root"
if [ -e "$root/ast-grep" ] || [ -L "$root/ast-grep" ]; then
  printf '%s\n' 'ast-grep skill already exists; review it before replacing it.' >&2
else
  cp -R skills/ast-grep "$root/ast-grep"
fi
```

## Provenance

Inspired by the [ast-grep agent skill](https://github.com/ast-grep/agent-skill) and implemented independently from the public [ast-grep CLI documentation](https://ast-grep.github.io/). This repository does not include that skill's files, marketplace manifests, or commit history; the upstream repository did not declare a license when checked.
