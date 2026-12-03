# GitHub Project Orchestrator

Coordinate GitHub development with separate implementation and review agents, from planning to merge.

## Install

With Node.js and npm installed, run:

```sh
npx skills add yumehiko/github-project-orchestrator
```

Choose your agent and installation scope when prompted. To install for a specific agent across all projects:

```sh
npx skills add yumehiko/github-project-orchestrator -g -a codex
# or
npx skills add yumehiko/github-project-orchestrator -g -a claude-code
```

See the [skills CLI documentation](https://github.com/vercel-labs/skills) for more options.

## Work intake

Use [Project Work Manager](skills/project-work-manager/SKILL.md) when deciding which project and session should take a request. It routes each independently reviewable bundle; GitHub Project Orchestrator then manages implementation and review within that bundle. Install both if your agent handles both roles.

## Use

Open your target repository and invoke the skill:

```text
$github-project-orchestrator Work on Issues #12 and #13. Delegate implementation and independent review. Use user mode for merge decisions.
```

In Claude Code, use `/github-project-orchestrator` instead of `$github-project-orchestrator`.

**Merge decisions default to `architect`:** the coordinating agent may merge within the authorized scope after review and required checks. Choose `user` mode to approve each merge yourself.

## What it does

- Uses Milestones for roadmap stages, Issues for tasks and progress, and PRs for implementation evidence.
- Delegates implementation and review to different agents in separate worktrees.
- Prefers lower-cost models for routine implementation and stronger reasoning for review when available. Works with a single model too.
- Uses Discussions for substantial decisions and preserves handoffs for later resumption. Projects are optional.
- After merging, synchronizes the canonical checkout and safely retires completed task worktrees, preserving uncommitted work and required assets.

Requires Git, authenticated GitHub access, and a host capable of starting subagents without inheriting the parent conversation. Designed for Codex, Claude Code, and compatible hosts; full live workflows have not yet been verified on every host. Conversations follow your preferred language.

See [SKILL.md](skills/github-project-orchestrator/SKILL.md) for the workflow and detailed rules. Feedback and contributions are welcome through [Issues](https://github.com/yumehiko/github-project-orchestrator/issues).

## License

[MIT](LICENSE).
