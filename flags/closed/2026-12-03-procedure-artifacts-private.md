---
type: procedure
page:
raised_by: main
raised: 2026-12-03
status: closed
suggestion: "Make artifacts private, like learner/: gitignore `artifacts/*` except `artifacts/.gitkeep`; artifacts are written but never committed and never `git add -f`; they are not listed in index.md (tracked), so drop the 'Artifacts' entries and replace the section with a one-line 'Private' note like QA; update AGENTS.md (Structure, Page conventions/index rule, Study step 5, Artifact operation, Privacy if needed, Commits table: artifact = no commit), curator.md (Artifact procedure/commit), README.md and wiki-help where they say artifacts are committed or part of the sample content. Untrack the existing artifacts/chunking-and-embeddings.html with `git rm --cached` (file stays on disk)."
resolution: "Artifacts made private: gitignored, untracked, not indexed, no commit."
---
The repo is meant to stay usable as a template, so generated artifacts must
not go into git. Until now the framework committed each artifact and listed
it in index.md. Correction from the human: apply and commit.
