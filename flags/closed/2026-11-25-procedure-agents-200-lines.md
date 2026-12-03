---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Compress AGENTS.md to about 200 lines (currently ~495). (1) Language, onboarding welcome/menu and local preferences: the hooks already inject the exact instructions at runtime, so AGENTS.md keeps only 3-5 lines total: the language is asked once with a menu and remembered; a first-run welcome menu appears while the sample content exists; both live in the gitignored .claude/user-prefs.json, written only by the hooks (name the hooks). (2) Study, Ingest, Video, Artifact, Reset: rewrite each as a compact numbered list of at most ~6 short lines with the essentials only (who does each step, the single approval point, what gets committed, what goes to the final report). No prose explaining why. (3) Tighten the rest without dropping rules: Structure tree (one short comment per line), General rules, Page conventions (keep the frontmatter template), Roles table, Models table, Flags, Privacy, Commits (keep the examples table but short), Changes to this schema. Merge duplicated statements. Keep the Operations table with its 'Detail in' column. Don't move content into agent files unless it is agent-only. Verify against `git show HEAD:AGENTS.md` that no rule the main session or agents need is lost (hook-injected behavior counts as kept when the hook text covers it); list what was dropped on purpose. Commit: docs(schema)."
resolution: "AGENTS.md compressed from 495 to 241 lines (docs(schema) commit)"
---
`AGENTS.md` is still about 495 lines: the main session's procedures and the
language, onboarding and preferences sections are written out in full, and
the latter duplicate instructions the hooks already inject at runtime.
