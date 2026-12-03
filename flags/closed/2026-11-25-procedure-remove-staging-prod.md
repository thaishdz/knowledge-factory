---
type: procedure
page: ""
raised_by: main
raised: 2026-11-25
status: closed
suggestion: "Remove the staging/prod split from the framework. Each wiki is created from this repo as a GitHub template and then evolves on its own; there is no sync between repos. Concretely: (1) AGENTS.md: delete the 'Framework: staging and prod' section and the 'Promote' operation; remove Promote from the Roles table (curator 'Runs on'), the Operations table and the Commits table; remove the 'Prod only: framework files that differ from staging' lint check and 'A framework mismatch in prod' from Curate; in 'Procedure flags' drop the staging/prod routing (the flag always goes in this repo's flags/open/) and in Curate make the 'procedure' bullet apply in any repo with no reminder to promote; remove framework.txt from the Structure tree; in 'Changes to this schema' drop the prod/staging sentence. (2) wiki.config.md: remove the 'role' line. (3) Delete framework.txt and .claude/commands/promote.md. (4) .claude/agents/curator.md: remove promote from description and plan-mode list, the prod mismatch bullet, and the staging-only wording of the procedure bullet. (5) .claude/hooks/session-flags.sh: remove the prod block that reads staging_repo and counts procedure flags in staging, and its output line. (6) .claude/commands/wiki-help.md: remove any promote/staging mention. (7) README.md: remove the 'Staging and prod' section, the role/staging_repo setup step and the framework.txt line; explain instead that new wikis are created with GitHub's 'Use this template'. Grep the repo for staging|prod|promote|framework.txt|staging_repo afterwards: nothing should remain. Commits: docs(schema) for AGENTS.md, chore(config) for .claude/ + framework.txt + wiki.config.md, docs(readme) for README.md."
resolution: "Applied in afa42a7, f446fef and 1be16bc: staging/prod split, promote and framework.txt removed."
---
The framework assumes one staging repo and several prod repos kept in sync
with `promote`. The human has decided that each wiki is created from this
repo as a GitHub template and evolves independently, so the staging/prod
split, `framework.txt` and `promote` no longer apply and should be removed
everywhere they are referenced.
