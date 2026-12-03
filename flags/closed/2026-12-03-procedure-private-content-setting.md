---
type: procedure
page:
raised_by: main
raised: 2026-12-03
status: closed
suggestion: "Add a `private_content: local | committed` setting to wiki.config.md (template default: local). AGENTS.md Privacy: with `committed` (a personal branch), learner/, flags/, wiki/qa/ and artifacts/ are committed too, overriding the 'never committed' rules elsewhere; the agent that commits at the end of a task includes them; link-only sources and .claude/user-prefs.json stay out of git regardless. README: one line. On the personal branch, .gitignore drops those paths and the config says committed."
resolution: "Added private_content setting (local on main, committed on mi-wiki); schema, README and gitignore updated."
---
The human keeps the template on main and their own study on a personal
branch, and is fine with their private learning content being pushed on
that branch. The framework currently forbids committing it anywhere.
Requested directly by the human: apply and commit.
