# codeql-goose

> **Community project.** Not made, endorsed or supported by GitHub, the CodeQL team or the authors of Goose. It does not use CodeQL: it reads Goose source with a small lexer and reports through SARIF.

Goose here is the programming language at [aardappel/goose](https://github.com/aardappel/goose), not the Goose AI agent or the Goose database migration tool.

**Published on the GitHub Marketplace:** [Goose Analyzer for Code Scanning](https://github.com/marketplace/actions/goose-analyzer-for-code-scanning-unofficial).

Static checks for `*.goose` files that write [SARIF 2.1.0](https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html), so results appear under Code scanning next to CodeQL.

CodeQL does not analyze Goose. This project fills that gap in a limited way.

## Rules

| Rule | Level | What it flags |
| --- | --- | --- |
| `unchecked-result` | warning | `read_file`, `write_file`, `write_file_atomic` or `env` called as a statement, so the returned `bool` is dropped |
| `read-outside-root` | warning | `read_file`, `write_file` or `write_file_atomic` on an absolute path or one containing `..` |
| `literal-secret` | error | a `password`, `secret`, `token` or `api_key` name assigned a non-empty string literal |

There is no Goose parser. A lexer skips comments and reads strings, so text inside either is never reported. Rules look at call shapes only, so expect misses (aliased functions, calls built at runtime) and some false positives. Text the lexer cannot read becomes a SARIF notification.

## Use it in a repository

Add a job that checks out your repository and runs the action, pinned to a full commit SHA. A tag can be moved to other code later, so use the SHA even though the Marketplace's "Use latest version" button offers the tag. Get the SHA of the latest release with:

```bash
gh api "repos/flisk-sh/codeql-goose/commits/$(gh release view -R flisk-sh/codeql-goose --json tagName --jq .tagName)" --jq .sha
```

Then pin it, with that release's tag as a comment:

```yaml
name: 🔬 Goose

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  goose:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: flisk-sh/codeql-goose@<full commit SHA> # vX.Y.Z
```

Inputs:

- `patterns`: space-separated globs. Default `**/*.goose`.
- `category`: SARIF category in Code scanning. Default `/language:goose`.
- `fail-on-findings`: set to `"true"` to fail the step on any result. Default `"false"`, report only.

If no files match `patterns`, the analyzer logs a warning and writes an empty SARIF report. The scan still succeeds.

## Run it locally

```bash
python3 goose_analyze.py --root path/to/project --output codeql-goose.sarif
python3 -m unittest discover -s tests -t . -v
```

Python 3.9 or newer is enough. There are no dependencies.

`--root` must point to an existing directory. If it names a missing path or a file, the CLI exits with status 2 before writing a report.

## Status

Early. The rule set is small, each rule has tests, and the rules come from the standard library docs at [aardappel/goose](https://github.com/aardappel/goose). The action runs on GitHub in this repository's self test, on the fixtures, but not yet from another repository.

## Releasing

Releases are automatic. When a merge to `main` changes `goose_analyze.py` or `action.yml`, 🚀 Release picks the next version from the conventional commits since the last tag (`fix` is a patch, `feat` a minor), writes it into `TOOL_VERSION` in a commit that only the new tag points at, runs the tests, and creates the tag and GitHub release. The Marketplace listing follows the latest release by itself. To choose a bigger version, raise `TOOL_VERSION` on `main`.

## License

MIT. See [LICENSE](LICENSE).
