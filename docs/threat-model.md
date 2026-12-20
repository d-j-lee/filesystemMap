# fsmap trust boundaries

Protect the operator's files, repository metadata and control over local execution. A tree supplied for analysis may contain arbitrary filenames, repository settings, text, links and history. Treat a saved snapshot as external input too.

| Operation | Boundary to preserve | Evidence to check |
| --- | --- | --- |
| Walk and classify | Respect the selected root, exclusions, mount and link policies. Keep size accounting consistent for hard links. | A synthetic tree with excluded paths and repeat references gives the expected counts. |
| Inspect Git history | Use the guarded Git helpers for analysis. Comparing a worktree with the index must preserve the worktree-specific protections. | Compare summaries with repository-local configuration present and absent. |
| Render and share | Only intended metadata leaves the scan. Treat labels as text in every view. Paths alone can identify people and projects. | Use invented labels and a synthetic file with a recognizable body. Check the report and context for unintended content. |
| Verify a project | Build scripts, tests and configured verification commands require a trusted project. A successful scan does not grant that trust. | The user selects verification explicitly. Failed or stale checks cannot certify a later tree. |

An operator decides whether a report is safe to share. Use synthetic data for demonstrations. See [private reporting guidance](../SECURITY.md).
