# knowledge-factory

A personal wiki that maintains itself. Claude Code agents compile your
sources into linked markdown pages, flag what's missing instead of guessing,
fix the wiki from the sources, and quiz you on it with flashcards that adapt
to how you learn. It combines Andrej Karpathy's
[LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
pattern with Harrison Chase's
[knowledge factory](https://www.langchain.com/blog/knowledge-factory) idea
(see [`wiki/topics/knowledge-factory.md`](wiki/topics/knowledge-factory.md)):
the agents that **use** knowledge never **maintain** it.

![The knowledge loop and the learning loop](docs/loop.svg)

![A flashcard after revealing the answer](docs/flashcards.png)

## Contents

[Quick start](#quick-start) · [How it works](#how-it-works) · [What you can say](#what-you-can-say) · [A topic from start to finish](#a-topic-from-start-to-finish) · [Repo map](#repo-map) · [Flags](#flags) · [Settings](#settings) · [Privacy](#privacy) · [Commits](#commits) · [Tips and troubleshooting](#tips-and-troubleshooting) · [License](#license)

## Quick start

**Requirements:** [Claude Code](https://docs.anthropic.com/en/docs/claude-code).
[Obsidian](https://obsidian.md) is optional, to browse the wiki and its graph.

1. Click **Use this template** on GitHub (private if you need to).
2. Clone your copy and run `claude` in it.
3. Write anything (e.g. "hello"): Claude guides you through the sample
   content or starts your own wiki. Then say what you want to learn.
   `/wiki-help` shows what you can say and what's pending.

## How it works

You only talk to the **main session**. It picks the operation, writes the
plans you approve, delegates to the agents and reviews every commit. It never
writes pages or commits itself. Each agent has its own area, enforced by hooks:

| Agent | Runs on | Writes to | Commits |
|---|---|---|---|
| Tutor | Any question | `flags/open/`, `learner/trace/` | No |
| Auditor | Checking the wiki (`lint`) | `flags/open/` | No |
| Curator | Processing flags; approved plans (ingest, artifact, video, reset end); quiz cleanup | `wiki/`, `artifacts/`, `index.md`, `videos.md`, `flags/`; framework files for `procedure` flags | Yes |
| Mentor | Quiz, review, roadmap, next | `learner/`, `flags/open/` | No |
| Archivist | A source entering `raw/` | `raw/` (copies and moves), `raw/SOURCES.md`, `.git/info/exclude` | Yes |
| `Explore` | Lookups for the main session | Nothing (read-only) | No |

The rule behind it: whoever **uses** knowledge (tutor, mentor) never
**maintains** it. If they lack something or see an error, they raise a
[flag](#flags); the curator fixes the wiki from `raw/`, the source of truth.
Every claim on a page traces to a source, and gaps are written down instead
of invented.

## What you can say

No commands: write in plain words and the main session runs the agents.
`/wiki-help` shows a short version of this table plus what is pending.

| You write | Operation | What happens |
|---|---|---|
| "I want to learn RAG", "here's a RAG course" | Study | One plan to approve, then pages, checks, a visual summary and a quiz |
| Any question | Query | The tutor answers only from the wiki, citing pages; gaps become flags |
| "Quiz me on X" | Quiz | The mentor builds flashcards in `learner/cards/` and the session opens them |
| The pasted `QUIZ RESULTS` block | Quiz grading | The mentor grades, updates your profile and schedules reviews; the curator removes `learner/quiz.md` |
| "What's due today?" | Review | Flashcards for what is due |
| "Make me a study plan for X", "what's next?" | Roadmap | A step-by-step plan toward your goal (`learner/roadmap.md`) and your next step |
| "Make a visual summary of X" | Artifact | The curator writes `artifacts/<topic>.html` after you approve the pages it uses |
| "Add this source from `raw/`" | Ingest | The archivist files it, you approve a summary, the curator writes the pages |
| A video link (with its article) | Video | Saved in `videos.md` under the article; videos are never sources |
| "Check the wiki" | Lint, then Curate | The auditor raises flags, then the curator fixes what the sources allow |
| "Yes" to pending flags or a proposal | Curate | The curator processes them (all, or one) |
| "I want to start my own wiki", "clear the sample" | Reset | Shows what goes, asks for your settings and one confirmation, then empties the wiki |

## A topic from start to finish

You approve once, at the plan; the rest runs on its own.

1. **Scope.** Material you hand over is copied to the root of `raw/`
   (for URLs, save the page first). `Explore` checks what the wiki already covers.
2. **Plan.** You get the sources, the pages to create, the artifact, the quiz
   size and known gaps. If you have a roadmap, it says whether the topic fits
   your goal. You approve.
3. **Build.** For each source the archivist files and records it (one commit),
   then the curator writes the pages (one commit).
4. **Check.** The auditor runs `lint` and the curator handles its flags.
   `needs-source` and `needs-review` are listed for you, not blocking.
5. **Material.** The curator writes the artifact; the mentor builds the quiz
   and the session opens the flashcards.
6. **Report.** Pages, commits, gaps and the source that would fill them,
   decisions waiting for you.

## Repo map

| Path | What it is |
|---|---|
| `raw/` | Your sources (`articles/`, `papers/`, `repos/`, `assets/`); the root is the inbox. Read-only for the curator. `SOURCES.md` lists each source with origin and license |
| `wiki/` | The compiled pages: `entities/`, `topics/`, `comparisons/`, `timelines/`, SVG diagrams in `assets/`, private answers in `qa/` |
| `artifacts/` | Visual HTML summaries generated from the wiki; private, regenerable |
| `flags/` | `open/` and `closed/` flags; `TEMPLATE.md` is the format |
| `learner/` | Your learning data: `trace/`, `profile.md`, `review.md`, `roadmap.md`, `quiz.md`, `cards/` |
| `.claude/agents/` | The agents: tutor, auditor, curator, mentor, archivist, `Explore` |
| `.claude/hooks/` | Scripts that enforce who writes where, report pending flags and run onboarding |
| `.claude/scripts/` | `reset-wiki.sh` and `sample-content.txt` (what Reset removes) |
| `.claude/commands/` | `/wiki-help` |
| `.claude/user-prefs.json` | Local preferences written by the hooks (see Settings) |
| `wiki.config.md` | This repo's settings |
| `index.md` | Catalog of public pages by type |
| `videos.md` | Suggested videos, per article |
| `AGENTS.md` | The schema: rules every agent follows |
| `CLAUDE.md` | Only imports `AGENTS.md` and `wiki.config.md` |

## Flags

A flag is a note that something is missing or wrong. Agents raise them
instead of guessing; only the curator processes them. They live in
`flags/open/YYYY-MM-DD-<type>-<slug>.md`. At the start of a session you are told
what is pending and asked whether to process it.

| Type | Meaning |
|---|---|
| `missing` | The wiki lacks something a source covers |
| `contradiction` | Pages, or a page and a source, disagree |
| `stale` | A superseded claim, or an artifact older than its pages |
| `broken-link` | A wikilink with no page |
| `orphan` | A page with no incoming links, or an unembedded diagram |
| `structure` | Problems in the index, frontmatter, `videos.md` or the framework |
| `procedure` | You corrected *how* something is done; the rule change is proposed |

| Status | Meaning | What you do |
|---|---|---|
| `open` | Waiting to be processed | Say yes when offered |
| `needs-source` | `raw/` doesn't cover it | Add the source to `raw/` (or hand it over) and tell the session |
| `needs-review` | A fix is proposed (always for `contradiction`) | Read the proposal; approve or refuse |
| `closed` | Done, moved to `flags/closed/` with a resolution | Nothing |

## Settings

`wiki.config.md` (this repo only):

| Key | Meaning |
|---|---|
| `content_language` | Language of pages, `index.md`, flags, `learner/` and flashcards |
| `mixing` | Whether English section titles and set phrases are allowed in that language |
| `artifact_languages` | Languages offered by the switch in artifacts and flashcards |
| `private_content` | `local` or `committed`: see Privacy |
| `section_titles` | The four page section titles: content, open questions, related, sources |
| `flashcard_labels` | The four flashcard button labels |

`.claude/user-prefs.json` holds your conversation language and whether the
welcome was shown. It is local, written only by the hooks, and you never edit it.

## Privacy

- **By default (`local`)**: `learner/`, `wiki/qa/`, `artifacts/` and `flags/` are
  private. They are in `.gitignore` (only `flags/TEMPLATE.md` is tracked) and never committed.
- **`private_content: committed`** (a personal branch): those four are committed
  too by the agent that ends a task. The repo must then be yours alone.
- **Never in git, in either mode**: link-only sources (listed in `raw/SOURCES.md`,
  excluded through `.git/info/exclude`), `.claude/user-prefs.json`,
  `learner/trace/` (your questions), `learner/profile.md` and `learner/review.md`.
- Nothing private is sent to external services, and your email is never used or written anywhere.

## Commits

The agents commit, never you and never the main session. Messages are
English, imperative, lowercase conventional commits (`docs(wiki): ingest <source>`,
`fix(wiki): resolve missing flag on <page>`), unsigned, one operation each. Nothing is
pushed unless you ask. Closing a flag, answering a question or generating an
artifact makes no commit.

## Tips and troubleshooting

- Browse `wiki/` in Obsidian for the graph view and wikilinks.
- Sources with remote images: in Obsidian press `Cmd+Shift+D` ("Download
  attachments for current file"); agents can't.
- Sources that can't be redistributed are **link-only**: recorded with URL, kept
  out of git. If the file isn't on disk, the curator asks you for it (`needs-source`).
- `/wiki-help` shows what you can say, pending flags and a pending quiz.
- Before starting your own wiki, `.claude/scripts/reset-wiki.sh --dry-run` lists
  what Reset would delete; the real run needs a clean `git status` and spares
  `learner/`, `flags/` and `wiki/qa/`.
- To change how something is done, just say so. The session raises a
  `procedure` flag and follows the corrected behavior; a direct request is applied by the curator.
- Check `LICENSE-content` after a reset, since it covers the sample content.

## License

- Framework (schema, agents, hooks, commands, docs): [MIT](LICENSE).
- Sample wiki content (`wiki/`, `docs/`): [CC BY 4.0](LICENSE-content).
- Sources in `raw/` keep their own licenses, listed in `raw/SOURCES.md`.
