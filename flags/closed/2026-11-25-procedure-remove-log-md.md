---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Remove log.md. git log is the only history: commit subjects already carry date, type (Conventional Commit prefix) and description; files come from git show --stat; the optional one-line note goes in the commit body. Delete log.md, drop every rule, step, permission and lint check that writes or checks it, and point readers to git log instead."
resolution: "Removed log.md and every rule, step, permission and check that used it; git log is the only history."
---
`log.md` is defined as a 1:1 mirror of `git log` with nothing else in it.
It duplicates git, forces every commit to touch a second file, needs a
dedicated sync check in lint and a write exception in the archivist's hook.
The human asked directly for its removal: the request counts as approval.
