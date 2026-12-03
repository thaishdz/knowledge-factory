---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "At the start of every session, before anything else, the main session asks the human whether to talk in Spanish or English, and uses that language for the rest of the session (its replies and the agents' reports it relays). Wiki content, flags, learner/, artifacts and flashcards stay in `content_language`. In AGENTS.md > Language, replace 'Agents also talk to the human in that language' with this rule; add a reminder to the SessionStart hook (session-flags.sh) so it fires every session, even with no pending flags; update agent files that say they talk or report in the content language (tutor, curator, mentor) so they report in the language the main session asks for."
resolution: "Applied: conversation language asked at session start (AGENTS.md, session hook, agent files)."
---
The schema ties the language agents use to talk to the human to
`content_language`. The human wants to be asked at the start of every
session whether to converse in Spanish or English, independently of the
wiki's content language. The human asked for this directly: the request
counts as approval.
