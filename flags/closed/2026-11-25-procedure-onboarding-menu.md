---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Turn the first-run onboarding into a menu. In .claude/hooks/onboarding.sh, change the additionalContext instruction so that, in the reply to the human's first message, the main session calls the AskUserQuestion tool once with two questions (and does not ask the language separately in text): (1) header 'Language', question 'Idioma / Language?', options 'Español' and 'English'; (2) header 'Start', question asking what they want to do, options: 'Explore the sample' (description: ask something about RAG or take a quiz), 'Start my own wiki' (description: clears the sample and asks for language and titles: the Reset operation), 'What can I say' (description: shows /wiki-help). Write the second question's text, labels and descriptions in English in the hook; the main session renders them in the chosen language only after the answer, so keep the menu itself bilingual-neutral (English labels are fine). Before the menu, one or two lines of welcome (what this is: a wiki that agents build from your sources; you only write in plain words). After the answer: use the chosen language for the session; 'Explore the sample' -> suggest one concrete question about the sample and offer a quiz; 'Start my own wiki' -> run the Reset operation from its step 1 (dry run, then ask the config values and the single confirmation); 'What can I say' -> show the /wiki-help guide; 'Other' -> act on what they wrote. If the human's first message already asked for something concrete, still show the menu first, then carry on. In session-flags.sh, when the welcome is shown (sample content present, marker absent), the language instruction should say the language will be asked in the onboarding menu, so it isn't asked twice. Update the onboarding description in AGENTS.md (Reset section / hooks bullet) to mention the menu. Test both hooks with jq in a fresh clone. Commits: chore(config) for .claude/, docs(schema) for AGENTS.md."
resolution: "Onboarding turned into an AskUserQuestion menu (language + start); applied in a0b08f7 and 4d8fa21"
---
The first-run welcome lists the paths as plain text and asks the language
in a separate question. A single menu (language + what to do) is clearer
for someone who has just copied the template.
