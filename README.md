# A perl extension for Zed

## Installation

Rust must be installed via [rustup](https://rustup.rs) for dev extensions to work.

Clone the repository, then open Zed's extensions page and click "Install Dev Extension". Select the cloned directory and Zed will build and load the extension automatically.

Currently, this is a work in progress.

The grammar is set up with our [tree-sitter parser](https://github.com/tree-sitter-perl/tree-sitter-perl); queries are constantly being improved.

## Language servers

[`perl-lsp`](https://github.com/tree-sitter-perl/perl-lsp) is the default
language server, built on the same tree-sitter grammar. If `perl-lsp` is on
your `$PATH` (`cargo install perl-lsp`), the extension uses it; otherwise it
downloads the latest prebuilt release (Linux x86_64/aarch64, macOS Intel/Apple
Silicon, Windows x86_64). To keep the extension from downloading it:
```json
{
  "lsp": {
    "perl-lsp": {
      "settings": { "download": false }
    }
  }
}
```

### Using Perl Navigator

[Perl Navigator](https://github.com/bscan/PerlNavigator) is opt-in. To use
it instead of perl-lsp, name it in `language_servers`, and either put
`perlnavigator` on your `$PATH` or let the extension install it from npm with
`"download": true`:
```json
{
  "languages": {
    "Perl": {
      "language_servers": ["perlnavigator-server", "!perl-lsp", "..."]
    }
  },
  "lsp": {
    "perlnavigator-server": {
      "settings": {
        "download": true,
        "perlnavigator": {
          "includePaths": ["local/lib/perl5", "lib"]
        }
      }
    }
  }
}
```
To run both servers, leave out `"!perl-lsp"`. See Perl Navigator for its
configuration options.

Zed versions before 1.24 don't know about opt-in servers. They start Perl
Navigator whenever `perlnavigator` is on your `$PATH`, and otherwise show a
"Failed to run perlnavigator-server" notice. To turn it off there:
```json
{
  "languages": {
    "Perl": {
      "language_servers": ["!perlnavigator-server", "..."]
    }
  }
}
```

## Text objects

In Zed's vim mode, the extension provides these tree-sitter text objects:

| Object | Around (`a`) | Inside (`i`) | Matches |
| ------ | ------------ | ------------ | ------- |
| function | `af` | `if` | named/anonymous `sub`s and `method`s |
| class | `ac` | `ic` | block-form `package` and `class` declarations |
| comment | `gc` | — | comments (adjacent line comments group together) |

## Releasing

Bump `version` in `extension.toml` and merge it to `master`. The `Release`
workflow tags the merge commit, makes a GitHub release, and opens the PR on
[zed-industries/extensions](https://github.com/zed-industries/extensions) that
moves the `perl` submodule to the tag. Zed's maintainers merge that PR, and the
release reaches users when they do. A merge that leaves `version` alone
releases nothing.

The `Maintenance` workflow runs daily and opens a PR here when tree-sitter-perl
releases a new grammar. Both workflows use the `COMMITTER_TOKEN` secret, a
classic token with `public_repo` and `workflow`.

To check the queries against the pinned grammars locally: `script/check-queries`
(needs the `tree-sitter` CLI).
