---
type: procedure
page:
raised_by: main
raised: 2026-12-09
status: closed
suggestion: "Update .claude/commands/wiki-help.md to match AGENTS.md and the new README: (1) add rows for Ingest ('Add this source from raw/') and Artifact ('Make a visual summary of X'); (2) fix the closing privacy line, which says profile, quiz cards, saved answers, artifacts and flags never go into git: that is only true when private_content is not 'committed'. State it so it is correct in both modes (with committed, learner/, flags/, wiki/qa/ and artifacts/ are committed, except learner/trace/, profile.md, review.md, link-only sources and user-prefs.json, which never go in git). Keep the guide short and in its current style; don't change the shell listings. Commit as docs(schema): sync wiki-help with agents and readme."
resolution: "wiki-help now lists Ingest and Artifact and states the privacy rule for both private_content modes."
---
The human asked to fix /wiki-help: it omits Ingest and Artifact and its
privacy line is wrong on branches with private_content: committed. Direct
request for a framework change: counts as approval.
