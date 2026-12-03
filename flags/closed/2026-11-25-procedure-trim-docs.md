---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Trim AGENTS.md and README.md to what is fundamental to understand and run the wiki, without losing any rule. AGENTS.md (~720 -> ~200 lines): KEEP structure tree, general rules, language, page conventions (merge index.md and videos.md formats into it), roles + models table, flags essentials (types, states, file name, template, privacy), privacy, commits essentials, operations table, and short main-session steps for Study, Ingest, Video and Reset (the main session orchestrates those). MOVE, not delete, the detailed procedures to the agent that runs them: Curate + the writing steps of Ingest/Artifact + Artifact rules and visual style -> .claude/agents/curator.md; Quiz (generate and grade), Learner store, Flashcard HTML rules, Private QA proposals -> .claude/agents/mentor.md; Query -> .claude/agents/tutor.md; Lint checks -> .claude/agents/auditor.md; archivist-specific filing details -> .claude/agents/archivist.md. AGENTS.md says in one line per operation where its detail lives. Remove repetition (the same rule stated in several places). Update the agents' 'read AGENTS.md' references so they point to their own sections. README.md (~136 -> ~50 lines): what it is (3 sentences), requirements, the 3-step quick start, a short 'what you can say' table, privacy in two lines, license; KEEP the images in docs/ (loop.svg, flashcards.png); drop 'Why', the long agents and mentor sections, the structure tree and the sample-content detail. Also check .claude/commands/wiki-help.md still matches. Verification: before committing, list every rule/convention of the old AGENTS.md (git show HEAD:AGENTS.md) and confirm each one is in the new AGENTS.md or in an agent file; report anything dropped on purpose. Commits: docs(schema) for AGENTS.md + .claude/agents/ (one logical move; if the hooks forbid mixing, split as docs(schema) and chore(config)), docs(readme) for README.md."
resolution: "Moved agent procedures from AGENTS.md into agent files and trimmed README; no rules dropped"
---
`AGENTS.md` (about 720 lines) and `README.md` (about 136) are too long to
grasp quickly: procedures each agent runs are kept in the shared schema and
some rules are repeated. The essentials to understand and run the wiki get
lost.
