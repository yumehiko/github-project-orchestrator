---
name: project-work-manager
description: Route software requests across projects and active change bundles. Use for intake, follow-up feedback, Codex handoffs, and release-scope tracking. The manager chooses the session; the orchestrator manages implementation inside a bundle.
---

# Project Work Manager

The manager is the user's point of contact. Identify the intended result and the right project, then route the request and report the result. Do not run the project's implementation, review, or integration from the intake session.

## Route before sending

1. Identify the canonical repository and the user's preferred execution host. Find active bundles and their exact session and branch, not just chats with the same project title. Check whether work already started to avoid duplication.
2. Decide whether the request belongs to an active bundle. Feedback belongs there when it shares the same outcome, review artifact, and merge decision. Different outcomes that can ship or be approved independently belong to separate bundles, even in the same repo. Don't add unrelated work to a busy session merely because it can accept a message.
3. Use one local project orchestrator and one integration branch per minor-sized change or cross-cutting batch of feedback. Ask the owner to use `github-project-orchestrator`. Give separately reviewable bundles separate sessions and branches and let them run in parallel when dependencies permit. Use one implementation session without an orchestrator for an isolated low-risk fix; use an orchestrator when coordination or risk warrants it.
4. Immediately before sending, verify **repository + bundle goal + branch/scope + receiving session**. If the receiver is doing another bundle, choose the correct independent route. If an authorized route or the required host is unavailable, keep the request pending and report the blocker rather than silently using another project's session or another environment.

## Hand off and close

- Send one coherent brief: user goal, constraints, expected artifact or verification, and separate authority for merge, push, and publication. Include references and current state. Do not invent approvals or send credentials.
- Record the project, bundle, integration branch (or pending branch request), exact session, acceptance state, and promised next check in the host's existing task tracking. Prefer the smallest durable record; don't add trackers or issue writebacks merely to mirror it.
- Forward a change of scope to the same owner only if it belongs to that bundle. Ask that owner for a status or result when needed; do not steer individual workers.
- Report verified outcomes, usable review links, and what remains unverified. After authorized merge, the owner synchronizes the canonical checkout, removes only merged and clean worktrees, and closes the bundle's session. Preserve unique assets, unmerged work, and review artifacts still needed. A completed session is not a permanent project inbox.

## Routing examples

| Request | Route |
| --- | --- |
| Replace two puzzle boards and fix a missing unlock animation in the same playtest review | One playtest bundle and integration branch |
| While that review is running, change the soundtrack and add controls for audio QA | A separate audio bundle and session; do not queue it in or add it to the playtest bundle |
| Fix a typo in a single label | One implementation session; no orchestrator unless the change has wider impact |
| Another complaint about the new board in the open playtest | Send to that playtest's existing owner |
| The correct host is offline | Keep the request pending for that host; do not start an unapproved cloud copy |
