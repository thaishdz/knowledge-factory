---
type: procedure
page:
raised_by: main
raised: 2026-12-09
status: closed
suggestion: "Rewrite README.md so a newcomer can start in minutes and the owner can use it as a reminder of everything the framework does. Keep it in English, keep the current intro, images, Quick start and License. Add or improve: (1) a short table of contents; (2) 'How it works' with the agent roles table (who runs on what, who writes where, who commits), taken from AGENTS.md; (3) a full 'What you can say' cheat sheet covering every operation in AGENTS.md and /wiki-help (study, question, quiz, quiz results, review/what's due, roadmap/next, artifact, ingest one source, video, check the wiki, process flags, reset); (4) 'A topic from start to finish': the Study steps in plain words; (5) 'Repo map': one line per top folder and key file (raw/, wiki/, artifacts/, flags/, learner/, .claude/ agents hooks scripts commands, wiki.config.md, index.md, videos.md, AGENTS.md, CLAUDE.md); (6) 'Flags': what they are, types and states in a compact table, and what the human does for needs-source / needs-review; (7) 'Settings': each key in wiki.config.md with a one-line meaning, plus .claude/user-prefs.json (conversation language, written by hooks); (8) fix Privacy: artifacts/ is private too, and explain private_content (local vs committed) accurately per AGENTS.md, including what never goes in git (link-only sources, user-prefs.json, learner/trace, profile.md, review.md); (9) 'Commits': agents commit, unsigned conventional commits, no push unless asked; (10) 'Tips and troubleshooting': Obsidian for browsing, remote images need Cmd+Shift+D in Obsidian, link-only sources, /wiki-help for status, reset script --dry-run, how to correct a procedure (just say it; a procedure flag is raised). Every claim must match AGENTS.md, the agent files and hooks; don't invent features. Commit as docs(readme): make readme friendlier and complete."
resolution: "README.md rewritten per the suggestion and committed."
---
The human asked to update README.md so it is more usable and friendly for
anyone arriving at the repo, and a complete reminder of how everything works
for the owner. Direct request for a framework change: counts as approval.
