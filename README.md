# ai-skills

Simon's curated collection of [Agent Skills](https://www.skills.sh) for Claude Code, packaged as a single installable plugin.

Each skill is a folder under [`skills/`](skills/) containing a `SKILL.md` (plus any supporting files). The repo doubles as a **Claude Code plugin marketplace** so the whole set installs with one command.

## Included skills

### User-invoked

Reachable only when you type them (`disable-model-invocation: true`), because firing unbidden would be expensive or presumptuous.

- **[`daily-recap`](skills/daily-recap/SKILL.md)**: Your private morning recap. Lists the reviews that wait for you, the questions and MRs that other people wait on (GitLab to-dos, GitHub notifications, Jira comments, and Slack when it is connected), each with its age, and where you stopped work. Reads only, except that it marks the stale to-dos done that you pick.
- **[`daily-summary`](skills/daily-summary/SKILL.md)**: Write the daily stand-up update (Done, Blockers, MRs to review, Next) from your own Jira tickets and GitLab or GitHub activity since the previous working day. Maps each MR to its ticket and prints one block to paste into chat. Then lists stale MRs, wrong ticket statuses and work with no ticket, and applies only the clean-up actions you pick.
- **[`setup-ai-skills`](skills/setup-ai-skills/SKILL.md)**: Wire a repo up to this plugin by writing the marketplace and plugin declaration into its `.claude/settings.json`. Run once per repo.
- **[`waitwhat`](skills/waitwhat/SKILL.md)**: Stop, that last message did not land: re-pitch it in Simplified Technical English using the project's own vocabulary. Changes nothing and re-runs nothing.

### Model-suggested

Claude can load them when your request matches, so you do not have to remember to type them. They ask you first and do nothing until you say yes. Typing them skips the question.

- **[`feature`](skills/feature/SKILL.md)**: Build a feature with the engineering standards already in context. Inlines `codebase-design`, `tdd`, `clean-code`, `code-commenting`, `docs-sync`, and `git-conventions` at load time, ordered by when each applies, and arbitrates where they contradict each other. Ends with `review-loop`. With `--plan`, it first proposes a step-by-step plan in Simplified Technical English and waits for you to accept it. It stops after each slice, the clean-up, and the docs with the change staged in your checkout, and commits only when you say `go`; `--auto` runs without these stops. With `--worktree`, it works in a git worktree under `.claude/worktrees/`, leaves your checkout as it is, and shows each diff in the conversation. A typed `/feature` starts on Opus 5.6, but only until its first stop; run `/model claude-opus-5-6` to keep that model for the full run.
- **[`review-loop`](skills/review-loop/SKILL.md)**: Run a review skill, fix what blocks, and review again, until no severe or blocking finding is left or 10 rounds pass. Each round, a fresh Opus 5.6 agent at high effort runs `code-review high` on the branch; any review skill can replace it. It stops at each blocking finding: it explains the problem, stages the fix in your checkout, and waits for you to accept or decline it. `--auto` runs without these stops, `--worktree` lets it run in a linked worktree and shows each diff in the conversation, and `--until clean` also fixes the non-blocking findings.

### Model-invoked

Loaded automatically when the task matches, and also reachable by typing them.

- **[`clean-code`](skills/clean-code/SKILL.md)**: Robert C. Martin's *Clean Code* principles — naming, small functions, error handling, code smells.
- **[`code-commenting`](skills/code-commenting/SKILL.md)**: When and how to comment — the non-obvious "why", placement that survives refactors, comments readable in 10 months. Owns the rule that all comments and documentation are written in ASD-STE100 Simplified Technical English. Pairs with `clean-code`.
- **[`codebase-design`](skills/codebase-design/SKILL.md)**: Shared vocabulary for deep modules — interface, depth, seam, adapter, leverage, locality — plus deepening strategy and the design-it-twice pattern.
- **[`devcontainer-setup`](skills/devcontainer-setup/SKILL.md)**: Get a devcontainer in place before development, so the agent runs sandboxed away from host credentials. Asks first; not a hard gate.
- **[`docs-sync`](skills/docs-sync/SKILL.md)**: Find and fix the documentation a code change makes stale — grep the touched names across README, CLAUDE.md, and docs, then update or delete each hit. Doc changes ship in the same commit as the code. Pairs with `code-commenting`, which owns how the prose is written.
- **[`git-conventions`](skills/git-conventions/SKILL.md)**: Branch names from Jira tickets, Conventional Commits, and conventional MR titles that drive semantic release.
- **[`tdd`](skills/tdd/SKILL.md)**: Test-driven development: red → green → refactor, behavior-focused tests, vertical slices.

## Install

Add this repo as a marketplace, then install the plugin. All skills come with it.

```text
/plugin marketplace add Simon-Lind-glitch/ai-skills
/plugin install ai-skills@ai-skills
```

Verify with `/plugin` (it should show `ai-skills` as enabled). Model-invoked skills then activate automatically when a task matches their description, model-suggested ones ask before they start, and user-invoked ones wait until you type them.

To wire a specific repo up so the plugin loads for everyone who clones it, run `/ai-skills:setup-ai-skills` inside it.

## Adding more skills

This is a vendored collection — the skill files live in this repo, so nothing breaks if an upstream repo disappears. To add a skill:

1. Copy its folder into `skills/<skill-name>/` (must contain a `SKILL.md` with `name` and `description` frontmatter).
2. Add it to the `skills` array in `.claude-plugin/plugin.json`. The plugin ships exactly what that array lists, so a folder that is not in it is not installed.
3. Add a bullet to the matching section above, under **User-invoked**, **Model-suggested**, or **Model-invoked**. User-invoked means its frontmatter carries `disable-model-invocation: true`. Model-suggested means it starts with an "Ask first" section.
4. Record its source and licence in the table below.
5. Run `claude plugin validate . --strict`, then commit and push. Run `/plugin marketplace update ai-skills` to pick it up in a running session (a fresh install gets it automatically).

## Sources and licensing

The original work in this repo is MIT ([`LICENSE`](LICENSE)). Vendored skills remain under their upstream terms:

| Skill | Source | Upstream licence |
| --- | --- | --- |
| `clean-code` | [ClawForge](https://github.com/jackjin1997/ClawForge) | None declared |
| `codebase-design` | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| `tdd` | [mattpocock/skills](https://github.com/mattpocock/skills) | MIT |
| `waitwhat` | [mattpocock/skills](https://github.com/mattpocock/skills) (`wait-what`) | MIT |
| `code-commenting` | Team convention | — |
| `daily-recap` | Team convention | — |
| `daily-summary` | Team convention | — |
| `devcontainer-setup` | Team convention | — |
| `docs-sync` | Team convention | — |
| `feature` | Team convention | — |
| `git-conventions` | Team convention | — |
| `review-loop` | Team convention | — |
| `setup-ai-skills` | Team convention | — |

Two upstreams declare no licence, so no licence is claimed over their content here; they are vendored with attribution, and removing them is the remedy if an author objects.

## Credits

The vendored skills are authored by their upstream maintainers (linked above) and copied in for convenience. All credit for that content goes to them.
