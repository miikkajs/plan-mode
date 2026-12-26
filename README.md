# plan-mode

An agent skill that makes a coding agent agree the shape of the work before it touches code, then execute it in phases, a subagent per step, with a review at each boundary.

## Why

- You describe a change and the agent starts editing. By the time you see the first diff, a design decision you cared about has been made for you, in a file you did not expect, and unwinding it costs more than the change was worth.
- "Looks good" gets taken as consent. An agent that reads reactions as approval will eventually read one as approval that was never meant as any.
- The plan drifts under execution. Small edits are exactly the ones that slip past a review boundary, so what ships is not what was agreed.
- One agent writes, reviews and verifies its own work in a single context, so the edits arrive as one undifferentiated pile and the small ones are never looked at by anybody.
- Ceremony lands on a request that was already settled, and the work gets planned twice over instead of done.

## What it does

- Sizes the work first, so a trivial request stays trivial and an opt-out means the work happens now.
- Grills the open questions depth first with no question cap, re-asks vague answers, asks every call you can answer instead of assuming it, and sends the ones the repo can answer to explorer agents rather than to you.
- Writes the plan in a fixed shape every time, so you read it the same way twice, with a short summary and the few things to know before you say Go right after the goal.
- Takes approval as one literal word, Go. It runs every step back to back; add a stop if you want one ("Go, stop after step 2"). A plan edit without a Go re-opens the gate.
- Plans the pull request first when the target repo allows one. Execution checks the remote and permissions before pushing and keeps a checklist in the PR. Local-only work and scripted publication follow the repo's rules.
- Hands every implementation step to a subagent under a brief (goal, files in scope, what not to touch, the report wanted back), leaving the main agent version control, builds, tests and triage rather than code of its own.
- Treats the plan's Steps table as the dispatch table: independent steps in parallel, dependent ones in order, the split stated in the plan. A host without subagents runs the same steps in order in the main context.
- Names in the Steps table, per step, which agent runs it (one the host provides or the repo defines), the exact model and the effort level, so the plan means the same thing when another session executes it.
- Tracks each step with the host's progress tool or numbered updates. A runtime change ends with a separate hands-on check after automated tests unless you chose automated tests only.
- Executes in phases, reviewing each phase's diff at its boundary, with the review, the fixes and the verification dispatched out too. Ordinary bugs the review finds are fixed without stopping; one that risks security or data stops the work.
- Proves a bug before fixing it: a bug fix reproduces the bug end to end in the running thing before any fix step, with the exact steps and the failing observation written into the plan, and reruns those same steps on the fixed code. A bug that cannot be reproduced is named as such, with the reason and the evidence that stands in for it.
- Saves screenshots of every end-to-end run, reproduction and verification alike, to a path the plan names, or the raw output where there is nothing to see.
- Stops separately at a destructive step (deploy, delete, purge, drop, a `--commit` run, external send, force push, schema migration, anything irreversible), for its own yes after Go.

The rules themselves live in `plugins/plan-mode/skills/plan-mode/SKILL.md`, one markdown file: shared by the Claude Code and Codex plugins. Copilot and Cursor can load the same file directly.

## Install

### Claude Code

From GitHub:

```
claude plugin marketplace add miikkajs/plan-mode
claude plugin install plan-mode@miikkajs
```

From a local checkout, for development (the marketplace is named `miikkajs` and holds the one plugin, `plan-mode`):

```
claude plugin marketplace add /path/to/plan-mode
claude plugin install plan-mode@miikkajs
```

### Codex CLI

With a CLI that supports `codex plugin`, run these commands from the root of this checkout. Keep the checkout in place as the local marketplace.

```sh
codex plugin marketplace add "$PWD"
codex plugin add plan-mode@miikkajs
codex plugin list --marketplace miikkajs
```

Open a new Codex session in your target project. In the skill picker, select `$plan-mode:plan-mode`. Try this in a disposable project with no remote.

> $plan-mode:plan-mode Add a function that doubles an integer in double.py and cover zero and negative numbers in test_double.py. Use Python unittest on the current branch. Work locally in this session without subagents.

Check that Codex shows a Steps table and waits without editing. Reply “looks good” and check that the files remain unchanged. Reply `Go` to run the steps, then check the diff and run `python3 -m unittest`. The skill works in an ordinary editing session. If you also use Codex's built-in Plan mode, switch back to an editing mode for implementation.

### Project install for Codex, Copilot and Cursor

For a shared checkout or cloud task that loads repository skills, copy the file from this checkout into the target project and commit it there. Choose one installation method to avoid duplicate skills. The standalone Codex name is `$plan-mode`.

```sh
target=/path/to/your/project
mkdir -p "$target/.agents/skills/plan-mode"
cp plugins/plan-mode/skills/plan-mode/SKILL.md "$target/.agents/skills/plan-mode/"
```

| Host | Where the file goes |
| --- | --- |
| OpenAI Codex | `.agents/skills/plan-mode/SKILL.md` |
| GitHub Copilot | `.github/skills/plan-mode/SKILL.md`. Copilot also reads `.claude/skills/` and `.agents/skills/`, so a Codex install is picked up as it stands |
| Cursor | `.agents/skills/plan-mode/SKILL.md`. Cursor also reads `.cursor/skills/`, `.claude/skills/` and `.codex/skills/` |

Codex, Cursor and Copilot all read `.agents/skills/`, so one install covers all three. For local development, symlink it from the target project and a `git pull` updates every host at once:

```
skill=/path/to/plan-mode/plugins/plan-mode/skills/plan-mode/SKILL.md

mkdir -p .agents/skills/plan-mode
ln -s "$skill" .agents/skills/plan-mode/SKILL.md
```

Those paths are per project; a host that also reads a user-level skills directory takes the same file in the same shape there. `.cursor/agents/`, `.claude/agents/` and `.codex/agents/` are not skill directories: the file parses there, but registers as a subagent to dispatch rather than as a skill the main agent loads, which inverts a skill whose whole point is telling the main agent what to do.

## Limits

- Codex CLI installation and skill discovery have been tested in an isolated home. The full workflow has only been exercised on Claude Code.
- Codex uses sequential execution and in-context review when delegation is restricted. Model selection, independent review and publication depend on session permissions.
- It is prompt text. A model can read it and still do something else, and nothing here enforces the gate at the tool layer. It shifts the default; it is not a lock.
- The tier boundaries are judgement calls. Conditions like "nothing for the user to decide" are applied by a model to your request, and a request near the line can land on either side of it.

## Licence

MIT. See `LICENSE`.
