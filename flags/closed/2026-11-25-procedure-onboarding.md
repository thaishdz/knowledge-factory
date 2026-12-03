---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Add a first-run onboarding. (1) .claude/hooks/session-flags.sh: if any path in .claude/scripts/sample-content.txt exists on disk AND .claude/.onboarded does not exist, add to additionalContext an instruction for the main session: right after asking the conversation language, welcome the human in a few lines (what this is: a wiki that agents build from your sources; you only write in plain words), then offer two paths: explore the sample first (e.g. ask something about RAG, or ask for a quiz) or start your own wiki (the Reset operation). Then the hook creates .claude/.onboarded so it is shown only once. Keep the existing flag report and language question working, including when there are no flags. (2) .gitignore: add .claude/.onboarded. (3) .claude/commands/wiki-help.md: when any manifest path still exists (use a !`...` listing like the existing ones, allowed by allowed-tools), add a line at the top: this is the sample wiki; say 'I want to start my own wiki' to clear it. (4) README.md Quick start: reduce to three steps: Use this template (make it private if needed) -> clone and run `claude` in it -> Claude welcomes you and guides you (explore the sample or start your own wiki; the reset asks for language and titles, so no manual edit of wiki.config.md). Keep the Obsidian note. (5) AGENTS.md: mention the one-time welcome in the SessionStart hook bullet (Roles) and in the Reset section (how it is usually triggered), plus .claude/.onboarded in the Structure tree if it fits. Commits: chore(config) for .claude/ + .gitignore, docs(schema) for AGENTS.md, docs(readme) for README.md."
resolution: "Applied: hook welcome + marker, gitignore, wiki-help line, README quick start, AGENTS.md mentions."
---
A copy of the template gives no guidance on first use: nothing tells the
human what the repo is, that the content is a sample, or how to start their
own wiki, and the README still asks for a manual edit of `wiki.config.md`
that the Reset operation already covers.
