---
tags:
  - claude
  - claude code
  - ai
---

[🏡 Home](../index.md) > [Learning](index.md) > 🤖 Claude Code

# 🤖 Claude Code

## 📜 CLAUDE.md files
Instructions Claude reads at the start of every session.

- `~/.claude/CLAUDE.md`: **user-level**, for all your projects (e.g. "correct my English").
- `<project>/CLAUDE.md`: **project-level**, committed, shared with the team (rules, structure, workflow).
- A **nested** `CLAUDE.md` in a sub-folder holds rules that only matter there.
- Keep it short and **made of rules**. The steps of a task go in a skill, and skills **point to** CLAUDE.md sections instead of copying them, so a rule lives in one place.
- **Memory vs CLAUDE.md**: memory holds facts about *you* and how you like to work (feedback, preferences); CLAUDE.md holds the *project's* rules.

## 🧠 Memory
Plain Markdown files on **your computer**, that Claude writes and reads with its normal file tools. Nothing is "learned": what isn't in a file is forgotten.

- **Where**: `~/.claude/projects/<project path>/memory/`, e.g. `~/.claude/projects/d--workspace-my-app/memory/`. One folder **per project folder**: a memory saved in one project doesn't exist in another.
- **How it's remembered**:
  - `MEMORY.md` is the **index**, one line per memory. It's loaded into the context at the start of **every session** of that project.
  - Each memory is its own file (one fact), read **only when it seems relevant** to the task.
- **What goes in it**: things the code and git can't tell: who you are, your feedback on how Claude should work (with the *why*), ongoing decisions, links to external resources.
- **What doesn't**: the project's rules (→ CLAUDE.md), code structure, past fixes (→ git), anything only useful in the current conversation.
- Say "**remember that…**" to save one, "**forget…**" to remove one. They're plain files: you can read, edit or delete them yourself.
- **A preference for all your projects** goes in `~/.claude/CLAUDE.md`, not in memory, since memory is per project.
- `autoMemoryEnabled: false` in settings turns it off for a project.

### Memory or CLAUDE.md?
| | Memory | CLAUDE.md |
|---|---|---|
| Written by | Claude, when you ask (or when it learns something useful) | You (or Claude, when asked) |
| Scope | One project folder, only you | Project (shared in git) or user (all projects) |
| Loaded | Index at start, files when relevant | Whole file, at every start |
| Holds | Facts about you and your work | Rules |

### 📚️ Sources
- [Memory](https://code.claude.com/docs/en/memory)

## 🛠️ Skills
A skill is the steps of a task, written once, run the same way every time.

- One folder per skill: `.claude/skills/<name>/SKILL.md`, with a front matter:
  ```md
  ---
  name: pr
  description: Review the branch, fix what it finds, then push and open the pull request. Use it when I ask to push or to open a pull request.
  ---
  ```
- Claude runs it when you type `/<name>`, **or by itself** when your request matches its `description`: write the description as "what it does + when to use it".
- A skill can call **other skills** (your own, or built-in ones like `/code-review`), but **not CLI commands** (`/clear`, `/compact`, `/config`): only you can type those.
- Some built-in skills are **user-only** (e.g. `/ship`, `/steward`): a skill can't start them.

### Skill, hook or subagent?
| | Triggered by | Use it for |
|---|---|---|
| **Skill** | You (or your request) | A task you repeat with the same steps |
| **Hook** | A technical event (tool call, stop, session start) | Something that must happen every time, without asking |
| **Subagent** | Claude, when asked | A big self-contained job where you only need the result |

## 🪝 Hooks
Shell commands run by Claude Code on an **event**, configured in `settings.json`.

- An "intention" (*"when I tell you to push"*) is not an event: use a skill.
- A hook **can't** run `/clear`, and **can't change the permission mode** (it can only read it).
- **Stop hook**: runs when Claude finishes answering, e.g. run the CI checks and send the failures back to Claude.
- **SessionStart** hook: its matcher `clear` fires after a `/clear`.

### 📚️ Sources
- [Hooks reference](https://code.claude.com/docs/en/hooks)

## 🤖 Subagents
A separate Claude with its **own empty context**: it gets a task, works alone, and sends back **one final report**.

- The report is a message in the conversation: **`/clear` loses it**. Ask the subagent to write its findings to a file (e.g. `.claude/reports/<topic>.md`, ignored by git) to keep them.
- Can run **in the background** while you keep working. Don't `/clear` before it finishes.
- **Custom subagents**: `.claude/agents/<name>.md` (e.g. a `rules-reviewer` that checks changes against CLAUDE.md). The definition stays; each run starts fresh.
- **Fresh agent vs fork**: a fresh agent starts cold and needs the full context in its prompt; a **fork** inherits the whole conversation.
- A subagent doesn't "learn": what makes later sessions faster is **what gets written down**.

### When to use one
- ✅ Large searches where you only need the conclusion.
- ✅ Fresh eyes: a review by someone who didn't write the code.
- ✅ Independent tasks in parallel.
- ❌ Small tasks: it rediscovers what the main session already knows.
- ❌ Work that needs your feedback halfway: it can't ask you questions.
- ❌ When you'll need the details afterwards anyway.

## 🗺️ Plan mode
Claude can only **read and propose a plan** until you approve it.

- `Shift+Tab` cycles through the modes.
- Make it the default with `permissions.defaultMode` in a settings file:
  ```json
  { "permissions": { "defaultMode": "plan" } }
  ```
- Settings files and their scope:

| File | Scope | In git |
|---|---|---|
| `~/.claude/settings.json` | All your projects | — |
| `.claude/settings.json` | The project, for the team | ✅ |
| `.claude/settings.local.json` | The project, only for you | ❌ |

- `defaultMode` applies when a **session starts**; whether `/clear` resets the mode is not documented (check the mode under the prompt).
- A skill can end by switching back to plan mode (e.g. the last step of `/pr`).
- `showClearContextOnPlanAccept: true` adds a "clear context" choice when you approve a plan: the implementation starts from the plan alone.

### 📚️ Sources
- [Permission modes](https://code.claude.com/docs/en/permission-modes)

## 🌳 Worktrees
Several working folders for **one repository**, each on **its own branch**, sharing the same history.

```shell
git worktree add ../my-repo-forms -b feat/12-forms main  # new folder + branch
git worktree list
git worktree remove ../my-repo-forms
```

`claude --worktree` creates one for you (and removes it if nothing changed).

### Common uses
- Two Claude sessions in parallel, one per worktree: they never edit the same files.
- An urgent fix from `main` in the middle of a feature, without `git stash`.
- Reviewing or testing a pull request without leaving your branch.
- A long test run or migration in one folder while coding in the other.

### Best practices & traps
- **One branch per worktree**: git refuses the same branch twice.
- `npm install` in each worktree (sharing `node_modules` breaks if dependencies differ).
- **Untracked files aren't copied**: copy `.env.local` & co. yourself.
- **A local database is shared** by all worktrees: don't run migrations from two branches at once.
- One **port** per dev server (`npm run dev -- -p 3001`).
- Keep them **short-lived**: one task, push, `git worktree remove`.

## 🪜 Multi-step tasks & context
- No special mode: Claude acts, looks at the result, decides the next step. You choose **how** it runs: main conversation, plan mode, a skill, a subagent, a worktree (they combine).
- **Stop at decision points**: Claude asks where you have to choose; the steps in between can run alone.
- **Write down what must outlast the context**: plans, findings, decisions → files, CLAUDE.md, memory.
- **Check along the way** (e.g. a Stop hook running the checks), not only at the end.
- **Undo** with checkpoints: `Esc` `Esc` or `/rewind` brings back the code and the conversation.
- **`/clear` between unrelated tasks**, never in the middle of one. Clearing can't be automated (a branch change isn't always a new task).
