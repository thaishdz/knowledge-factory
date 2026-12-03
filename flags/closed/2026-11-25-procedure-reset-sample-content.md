---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Add an operation (internal name 'reset') that turns a fresh copy of this template into an empty wiki, triggered when the human says in plain words they want to start their own wiki / clear the sample content. It must: ask the human once for confirmation (main session), then remove the sample content (wiki pages in entities/topics/comparisons/timelines, wiki/assets/*.svg, artifacts/*.html, sources in raw/articles|papers|repos|assets), reset index.md, videos.md and raw/SOURCES.md to their empty skeletons, keep every folder (with .gitkeep where needed), keep wiki/qa/README.md, learner/README.md, flags/TEMPLATE.md and all framework files, ask for and write content_language/mixing/section_titles/flashcard_labels in wiki.config.md, and commit. Open points to design: rule 1 forbids deleting from raw/ and the hooks block the curator from raw/ and the archivist from deleting, so decide who removes the sample sources and how the rule and hooks allow it only for this operation; whether docs/ (README images) and LICENSE-content stay; whether README.md is left as is. Write the concrete change (files and diff) in this flag and set needs-review."
resolution: "Applied: reset operation, script and manifest (.claude/scripts/), curator, wiki-help and README edits"
---
A wiki created from this template starts with the sample content (pages,
sources, diagrams, index entries). There is no operation to clear it, and
rule 1 plus the write hooks prevent removing the sample sources from `raw/`,
so every new wiki has to be cleaned by hand.

## Proposal

### Decisions on the open points

1. **Who removes the sample sources in `raw/`.** Neither the curator nor
   the archivist: their hooks stay as they are. A versioned script,
   `.claude/scripts/reset-wiki.sh`, does every deletion and skeleton rewrite.
   The main session runs it with `Bash` (the write hooks only apply to
   subagents) after the human confirms. Then the curator (plan mode) writes
   `wiki.config.md` and makes the commit; it only stages and commits, so
   `guard-raw.sh` doesn't get in the way. Reasons: one auditable, testable
   place for the destructive step; no loosening of the hooks; the script is
   the only exception to rule 1.
2. **Rule 1.** Add an explicit exception, limited to this operation (see
   diff below).
3. **What the script deletes.** Only the paths listed in a manifest,
   `.claude/sample-content.txt` (one path per line: the template's sample
   pages, diagrams, sources and `.gitkeep`-less folders). It never deletes
   by pattern, so a wiki that already has its own content loses nothing
   except the sample files, and re-running it does nothing ("no sample
   content left"). Cost: whoever adds sample content to the template updates
   the manifest. The script also stops if `git status` is not clean.
4. **Link-only sample sources.** Their files are not in git (they are in
   `.git/info/exclude`), so a fresh template copy doesn't have them. The
   script uses `git rm -q --ignore-unmatch` plus `rm -f` for untracked
   files, and removes their lines from `.git/info/exclude` if present.
5. **`docs/` and `LICENSE-content`.** Keep both. `docs/` holds the README
   images (loop and flashcard screenshot), which belong to the framework
   docs, not the wiki. `LICENSE-content` stays untouched: the human chooses
   their own license for their content, and the final report reminds them
   of it. (It also names `wiki/`, `artifacts/`, `docs/` as covered; no edit
   proposed.)
6. **`README.md`.** Keep it, with two small edits: quick-start step 3 says
   to ask Claude to start a blank wiki instead of deleting files by hand,
   and the "Sample content" section notes that it disappears after the
   reset.
7. **Private data** (`learner/`, `flags/open|closed`, `wiki/qa/` except
   READMEs): never touched (they are ignored by git, and aren't sample
   content).
8. **Confirmation.** One confirmation by the main session, after a dry run
   (`reset-wiki.sh --dry-run`) that lists what will be deleted, and after
   it has asked the config values. Then no more questions.
9. **Trigger.** Plain words like "I want to start my own wiki" or "clear
   the sample content". If the human just says what they want to learn, it
   is Study, not reset.

### What the reset does (in order)

1. Main session: `reset-wiki.sh --dry-run`; shows the list and counts.
2. Main session asks, in one message: `content_language`, `mixing`,
   `section_titles`, `flashcard_labels` (suggesting the current values), and
   confirmation to delete.
3. Main session runs `reset-wiki.sh`: `git rm` / `rm` of every manifest path
   (pages in `wiki/entities|topics|comparisons|timelines`, `wiki/assets/*.svg`,
   `artifacts/*.html`, sample sources in `raw/articles|papers|repos|assets`
   and their media); keeps the folders (recreating `.gitkeep` where empty:
   `wiki/entities`, `wiki/topics`, `wiki/comparisons`, `wiki/timelines`,
   `wiki/assets`, `raw/*`, `artifacts`); rewrites `index.md`, `videos.md`
   and `raw/SOURCES.md` as empty skeletons.
4. Curator (plan mode) writes the four values into `wiki.config.md`, checks
   that no wikilink or index entry is left pointing to deleted pages, and
   commits: `docs(wiki): reset sample content`.
5. Main session reviews `git show --stat` and tells the human they can now
   say what they want to learn.

Kept: `wiki/qa/README.md`, `learner/README.md`, `flags/TEMPLATE.md`, all
framework files, `docs/`, `LICENSE`, `LICENSE-content`, `README.md`.

### Diffs

**AGENTS.md, rule 1**

```diff
-1. Never modify or delete anything in `raw/`, except moving a source from
-   its root to a category folder during an ingest, unchanged.
+1. Never modify or delete anything in `raw/`, except moving a source from
+   its root to a category folder during an ingest, unchanged, and the
+   sample sources the Reset operation removes with its script.
```

**AGENTS.md, Structure tree** (under `.claude/`)

```diff
   hooks/        Write limits per subagent; session-start flag report
+  scripts/      reset-wiki.sh and sample-content.txt (Reset operation)
   commands/     Slash commands for the human (/wiki-help)
```

**AGENTS.md, Operations table** (new row, after Study)

```diff
+| Wants to start their own wiki, or to clear the sample content | Reset | Main session + curator |
```

**AGENTS.md, Roles table, curator "Runs on"**: add `reset` after the
approved-plans list: `approved plans (...) and the end of a reset`.
Main-session "Writes to" cell stays (it only runs the script).

**AGENTS.md, Commits table** (new row)

```diff
+| Reset (sample content removed) | `docs(wiki): reset sample content` |
```

**AGENTS.md, new operation** (after "Promote" slot, i.e. after Quiz):

```markdown
### Reset

The human says they want to start their own wiki or clear the sample
content that ships with the template. Only on explicit request, never as
part of Study.

1. The main session runs `.claude/scripts/reset-wiki.sh --dry-run` and shows
   the human what will be deleted: sample pages, diagrams, artifacts and
   sources in `raw/`. If it reports no sample content, say so and stop.
2. In the same message it asks for `content_language`, `mixing`,
   `section_titles` and `flashcard_labels` (proposing the current values)
   and for one confirmation. Nothing is deleted before it.
3. The main session runs `.claude/scripts/reset-wiki.sh`. The script is the
   only thing allowed to delete from `raw/` (rule 1): it removes only the
   paths in `.claude/sample-content.txt`, keeps every folder (with
   `.gitkeep`) and rewrites `index.md`, `videos.md` and `raw/SOURCES.md` as
   empty skeletons. It stops if `git status` isn't clean. Private data
   (`learner/`, `flags/`, `wiki/qa/`) is never touched.
4. The curator (plan mode) writes the values the human gave into
   `wiki.config.md`, checks no link or index entry points to a deleted page
   and commits `docs(wiki): reset sample content`.
5. The main session reviews the commit and tells the human the wiki is
   empty and they can say what they want to learn. It reminds them to check
   `LICENSE-content`, which covered the sample content.
```

**.claude/agents/curator.md**: add `reset` to the plan-mode list in the
description and in "Plan mode" ("... a saved `wiki/qa/` page or the end of a
reset"), and the commit subject `docs(wiki): reset sample content`. Allowed
write for this plan: `wiki.config.md`. No hook change: `guard-raw.sh` keeps
blocking `raw/`; the curator only runs `git add -A` and `git commit`.

**.claude/scripts/reset-wiki.sh** (new, executable; sketch)

```bash
#!/bin/bash
# Reset operation: removes the template's sample content. Main session only.
set -euo pipefail
cd "${CLAUDE_PROJECT_DIR:-$(pwd)}"
manifest=.claude/sample-content.txt
dry=0; [ "${1:-}" = "--dry-run" ] && dry=1
mapfile -t files < <(grep -v '^#' "$manifest" | while read -r f; do [ -e "$f" ] && echo "$f"; done)
[ ${#files[@]} -eq 0 ] && { echo "No sample content left."; exit 0; }
printf '%s\n' "${files[@]}"
[ $dry -eq 1 ] && exit 0
[ -z "$(git status --porcelain)" ] || { echo "git status is not clean" >&2; exit 1; }
for f in "${files[@]}"; do
  git rm -q --ignore-unmatch -- "$f"; rm -f -- "$f"
  grep -vxF "$f" .git/info/exclude > .git/info/exclude.tmp || true
  mv .git/info/exclude.tmp .git/info/exclude
done
for d in wiki/entities wiki/topics wiki/comparisons wiki/timelines wiki/assets \
         artifacts raw/articles raw/papers raw/repos raw/assets; do
  mkdir -p "$d"; touch "$d/.gitkeep"
done
# skeletons: index.md (headings Entities, Topics, Comparisons, Timelines, QA,
# Artifacts, no entries), videos.md (title and intro only), raw/SOURCES.md
# (intro and table header only), written with heredocs.
git add -A
```

`.claude/sample-content.txt` lists today's sample files: the 9 pages in
`wiki/`, the 4 `wiki/assets/*.svg`, and the 2 sources in `raw/articles/`
(the link-only ones are listed too: absent on disk is fine).

**.claude/commands/wiki-help.md** (table row):

```diff
+| "I want to start my own wiki", "clear the sample content" | I show you what the template's sample content is, ask you for the language and titles, and after your yes I empty the wiki |
```

**README.md**

```diff
-3. Empty the sample content if you want a blank wiki: `wiki/`, `index.md`,
-   `raw/SOURCES.md`.
+3. For a blank wiki, tell Claude you want to start your own wiki: it shows
+   what will be removed (the sample content), asks you once and empties it.
```

and in "Sample content", add: "Asking Claude to start your own wiki removes
it (`LICENSE-content` stays for you to adjust)."

### Risks and notes

- The script is destructive and `git rm` is reversible only through git:
  mitigated by the clean-tree check, the manifest and the commit step
  (`git revert` undoes it).
- The manifest must be kept up to date when the template's sample content
  changes.
- `.claude/scripts/` is a new framework folder: no `framework.txt` exists
  any more, so nothing else to register.
- If the human prefers fewer moving parts, the alternative is to let the
  curator delete sample sources only for this operation by whitelisting the
  exact script path in `guard-raw.sh`; I don't recommend it because it
  makes the hook depend on a command string.

Approve with `curate 2026-11-25-procedure-reset-sample-content` to apply it.
