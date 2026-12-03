---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Replace the two local marker files (.claude/.onboarded and .claude/.language) with one gitignored JSON file of local user preferences, .claude/user-prefs.json, e.g. {\"language\": \"es\", \"onboarded\": true}. Don't use .claude/settings.local.json (that file belongs to Claude Code). Hooks: session-flags.sh and onboarding.sh read it with jq (missing or invalid file = no preferences); onboarding.sh sets onboarded=true; remember-language.sh sets language; every write merges with the existing keys (read, update with jq, write via a temp file and mv) so one key never wipes another, and a corrupt file is replaced instead of failing. Migration: if the old .claude/.onboarded or .claude/.language exist, the hooks fold them into the JSON and delete them. .gitignore: replace the two lines with .claude/user-prefs.json. AGENTS.md: describe the file once (keys, local only, never committed) and refer to it from the Language section and the hooks bullet; add it to the Structure tree. Test in a fresh clone with jq: fresh start, onboarding sets onboarded, language answer sets language keeping onboarded, migration from the old files, corrupt JSON. Commits: chore(config) for .claude/ + .gitignore, docs(schema) for AGENTS.md."
resolution: "Applied: .claude/user-prefs.json with prefs.sh helper, migration of old markers, AGENTS.md section"
---
Local user preferences are spread across one marker file per setting
(`.claude/.onboarded`, `.claude/.language`), which doesn't scale as more
preferences are added. One local JSON file is easier to read and extend.
