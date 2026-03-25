# TODO Tracker CLI — Design Spec

## Overview

A Rust CLI tool that scans codebases for TODO/FIXME/HACK comments with ripgrep-class speed and git-native temporal awareness. Zero config. Five commands. The value proposition is answering "what's new, what's old, and who owns it" — not just "what exists."

**Target user:** Individual developer managing their own tech debt.

## Key Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Rust | Ripgrep-class speed, single binary, `ignore` crate ecosystem |
| Parsing | Hybrid — regex default, tree-sitter `--accurate` | 90% coverage fast, 99% accuracy opt-in |
| Git integration | libgit2 (native) | Faster than shelling out, no git CLI dependency |
| Commands | 5: `list`, `new`, `blame`, `stale`, `stats` | Focused surface area, avoids scope creep |
| Config | Zero config, flags only | No `.todorc` files. Flags for everything. |
| Primary feature | `todo new` | "What changed" lens over "what exists" |

## Architecture

```
CLI (clap) → Scanner → Git Enricher → Formatter → stdout
                │
     ┌──────────┼──────────┐
 FileWalker  RegexMatcher  TreeSitterParser
 (ignore)    (regex)       (--accurate, opt-in)
```

### Components

1. **FileWalker** — Parallel directory traversal via `ignore` crate. Respects `.gitignore`, skips binaries, hidden dirs, `node_modules`/`vendor`/`target` by default.

2. **RegexMatcher** — Default mode. Scans file contents for `TODO|FIXME|HACK|XXX|BUG|NOTE`. Extracts tag, message, optional `(author)` or `(#issue)`. One regex pass per file.

3. **TreeSitterParser** — Activated with `--accurate`. Parses files into AST, walks comment nodes only, then regex-matches within those. Eliminates false positives from strings/identifiers. Initial language support (10 grammars): JavaScript, TypeScript, Python, Go, Rust, Java, C, C++, Ruby, Bash. Note: JS/TS and C/C++ each require separate tree-sitter grammars.

4. **Git Enricher** — Native git via `libgit2`. Adds author + timestamp per TODO. Used by `blame`, `new`, `stale`, `stats`. Faster than shelling out, no git CLI dependency.

5. **Formatter** — Colored grouped-by-file table for TTY, plain text for non-TTY. No `--format` flag in v1 — add it when a second format exists.

## Data Model

```rust
struct TodoItem {
    tag:        String,            // TODO, FIXME, HACK, etc.
    message:    String,            // The text after the tag
    file:       PathBuf,           // Relative path from repo root
    line:       usize,             // Line number
    column:     usize,             // Column offset
    author:     Option<String>,    // From TODO(name) in comment text
    issue_ref:  Option<String>,    // From TODO(#123) or TODO(JIRA-456)
    git_author: Option<String>,    // From git blame
    git_date:   Option<git2::Time>, // From git blame — when the line was last changed
}
```

- `author` is parsed from the comment text (e.g., `TODO(alice):`)
- `git_author` and `git_date` come from libgit2 blame, only populated when git enrichment is needed
- `issue_ref` extracted via regex for patterns like `#123`, `JIRA-456`, `GH-789`
- No priority field — tag type (FIXME > HACK > TODO > NOTE) implies severity

## Commands

### `todo` / `todo list`

Default command. Scan and display all TODOs.

```
$ todo
src/auth/login.rs
  L42  TODO   Implement rate limiting
  L87  FIXME  Race condition on token refresh

src/api/handler.rs
  L15  HACK   Workaround for upstream bug

── 3 items │ 1 TODO │ 1 FIXME │ 1 HACK ──
```

Flags: `--tag=FIXME`, `--path=src/`, `--accurate`, `--no-color`

**Global flags** (available on all commands): `--tag`, `--path`, `--accurate`, `--no-color`, `--max-filesize`, `--follow-symlinks`

### `todo new`

**Primary feature.** TODOs added since a git ref.

```
$ todo new              # since last commit
$ todo new HEAD~5       # since 5 commits ago
$ todo new v1.2.0       # since tag
$ todo new --since=7d   # since 7 days ago
```

**Semantics:** Diff-line-based. Uses libgit2 to diff the ref against HEAD, then scans only added lines (`+`) for TODO patterns. Fast because it only touches changed files.

**Known limitation:** A TODO that was moved (e.g., by refactor) appears as a deletion + addition in the diff, so it will be reported as "new." This is an acceptable trade-off — the alternative (set-difference between full scans at two refs) is much slower and the moved-TODO case is uncommon.

**`--since=Nd` implementation note:** Time-based refs like `--since=7d` require walking the commit log via `git_revwalk` to find the first commit before `now - N days`, then diffing from that commit. This is distinct from resolving a named ref like `HEAD~5`.

### `todo blame`

Every TODO with author + age.

```
$ todo blame
src/auth/login.rs
  L42  TODO  alice  3d ago   Implement rate limiting
  L87  FIXME bob    287d ago Race condition on token refresh
```

### `todo stale`

TODOs older than a threshold (default: 90 days).

```
$ todo stale            # older than 90d
$ todo stale --days=30  # older than 30d
```

### `todo stats`

Summary counts. "Oldest" and "Newest" are based on `git_date` from blame (when the line was last modified).

```
$ todo stats
  TODO: 12  FIXME: 4  HACK: 2  NOTE: 7  Total: 25
  Oldest: 483d (src/legacy.rs:12)
  Newest: 1d (src/api/handler.rs:15)
```

**Note:** `blame`, `stale`, and `stats` all use `git_date` (blame timestamp) consistently for age calculations. These commands are inherently slower than `list` because they require per-file blame calls — O(files x history depth). This is acceptable for the target use case (individual dev, typical repos).

## Error Handling & Edge Cases

| Scenario | Behavior |
|----------|----------|
| Not a git repo | `list` works. `new`/`blame`/`stale`/`stats` print clear error. |
| Binary files | Skipped automatically by `ignore` crate content detection. |
| Huge files (>10MB) | Skip with warning to stderr. Configurable via `--max-filesize`. |
| No TODOs found | Clean exit (code 0), prints "No TODOs found." |
| Unknown file for tree-sitter | Falls back to regex silently in `--accurate` mode. |
| Detached HEAD / shallow clone | Degrade gracefully. Warn if blame data is incomplete. |
| Non-UTF8 files | Skip with warning. Don't crash. |
| Symlinks | Don't follow by default (avoids loops). `--follow-symlinks` to opt in. |

## Testing Strategy

1. **Unit tests** — Regex matcher (pattern coverage, edge cases like `TODO` inside URLs, `TODO(author):` extraction), tree-sitter parser (per-language comment extraction), formatter output.

2. **Integration tests** — Temp git repos with known TODO files. Run each command end-to-end, assert on stdout. Test `todo new` with staged commits, `todo blame` with known authors, `todo stale` with backdated commits.

3. **Fixture files** — `tests/fixtures/` directory with sample files per language: TODOs in strings, multiline comments, nested comments, `TODO` as variable name, UTF-8 edge cases.

No mocking libgit2 — real git repos in temp dirs for integration tests.

## Key Crate Dependencies

- `clap` — CLI argument parsing
- `ignore` — Parallel .gitignore-aware file walking (from ripgrep)
- `regex` — Pattern matching
- `tree-sitter` + language grammars — Accurate comment-only parsing
- `git2` — libgit2 bindings for blame/log/diff
- `termcolor` or `owo-colors` — Terminal coloring with NO_COLOR support

## Non-Goals (v1)

- Config files (`.todorc`, TOML, YAML)
- Watch mode / live updates
- JSON/SARIF/Markdown output formats
- Editor plugins or LSP
- CI gate mode (`todo check`)
- Issue tracker integration
- WASM plugin system
- Web dashboard
