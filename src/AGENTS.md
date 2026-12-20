# fsmap Rust code

Follow the [repository rules](../AGENTS.md) and the [architecture](../docs/ARCHITECTURE.md).
Use synthetic directory trees for regression tests.

## Code Review Rules

- Preserve the scan boundary selected by the caller. Flag lookup paths that follow links unexpectedly or count the same underlying data twice.
- Route Git operations through the existing helpers. Use the worktree helper when comparing working files with the index. Preserve the documented exception for recording a verified tree in a trusted build.
- Keep file bodies and commit messages out of reports, context and exports. Diagnostic output for the current trusted verification session must remain local to that session.
