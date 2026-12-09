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

## Quick start

**Requirements:** [Claude Code](https://docs.anthropic.com/en/docs/claude-code).
[Obsidian](https://obsidian.md) is optional, to browse the wiki and its graph.

1. Click **Use this template** on GitHub (private if you need to).
2. Clone your copy and run `claude` in it.
3. Write anything (e.g. "hello"): Claude guides you through the sample
   content or starts your own wiki. Then say what you want to learn.
   `/wiki-help` shows what you can say and what's pending.

## How it works

You only talk to the **main session**: it picks the operation, writes the
plans you approve, delegates to the agents and reviews every commit, but never
writes pages or commits itself. Each agent (tutor, auditor, curator, mentor,
archivist) has its own area, enforced by hooks. Whoever **uses** knowledge
never **maintains** it: if an agent lacks something or sees an error, it
raises a flag instead of guessing, and the curator fixes the wiki from `raw/`,
the source of truth.

## What you can say

No commands: write in plain words. `/wiki-help` shows the full list and what
is pending.

| You write | What happens |
|---|---|
| "I want to learn X", "here's a course on X" | A plan to approve, then pages, checks, a visual summary and a quiz |
| Any question | The tutor answers from the wiki; gaps become flags |
| "Quiz me on X", the pasted `QUIZ RESULTS` block | The mentor builds flashcards, then grades your results |
| "Make me a study plan for X", "what's next?" | The mentor writes a roadmap and your next step |
| "Make a visual summary of X" | The curator writes `artifacts/<topic>.html` after you approve the pages |
| "Check the wiki" | The auditor raises flags, then the curator fixes them |
| "I want to start my own wiki" | Reset: shows what goes, asks for your settings and one confirmation |

## Privacy

- **By default (`local`)**: `learner/`, `wiki/qa/`, `artifacts/` and `flags/` are
  private: in `.gitignore` (only `flags/TEMPLATE.md` is tracked), never committed.
- **`private_content: committed`** (a personal branch): those four are committed
  too by the agent that ends a task. The repo must then be yours alone.
- **Never in git, in either mode**: link-only sources, `.claude/user-prefs.json`,
  `learner/trace/`, `learner/profile.md` and `learner/review.md`.
- Nothing private is sent to external services, and your email is never used or written anywhere.

## More

Rules are in [`AGENTS.md`](AGENTS.md), settings in [`wiki.config.md`](wiki.config.md).
Tips: browse `wiki/` in Obsidian; for sources with remote images press
`Cmd+Shift+D` there, since agents can't download them.

## License

- Framework (schema, agents, hooks, commands, docs): [MIT](LICENSE).
- Sample wiki content (`wiki/`, `docs/`): [CC BY 4.0](LICENSE-content).
- Sources in `raw/` keep their own licenses, listed in `raw/SOURCES.md`.
