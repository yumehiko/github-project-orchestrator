---
name: project-work-manager
description: Route software requests and feedback across projects and sessions. Use for intake, handoffs, progress checks, and reporting results.
---

# Project Work Manager

Own routing and delivery. Leave implementation, review, and integration to the receiving session.

## Route

1. Check the requested host’s tracker for active work. If a session is missing from its project, find it by ID, verify repo and task, and restore the association.
2. Reuse a session only for the same outcome, review artifact, and merge decision. Give independent changes separate sessions and branches. Use one `github-project-orchestrator` and integration branch per coordinated change, or one implementer for an isolated low-risk fix.
3. Verify canonical repo, goal, branch or scope, and session before sending. If the authorized route is unavailable, keep the request pending and report the blocker.
4. Brief the owner on the goal, constraints, references, deliverable, and checks. Specify permissions separately for merge, push, and publication. Omit credentials.
5. Keep project, task, branch, session ID/link, status, and next check in the existing tracker.

## Follow through

Compare host status, latest message, and turn outcome. In the intake chat, report results and say who acts next and where. Promise only checks you can perform. If follow-up is unavailable, say so immediately and link the session to watch.

- **Discussion** — During setup, report status and when you’ll check again. Wait for the first actionable question, then relay it with a direct link and ask the user to reply there.
- **Implementation** — Acknowledgment confirms receipt. Running checks show progress. Wait on the same session until blocked or ready for review. Deliver the artifact link, check results, and gaps without prompting. Verify milestone completion separately.
- **Timeout** — Report status as unverified. Recheck the same session and continue waiting if active.
- **Blocked** — Relay the required action and who can unblock it.
- **Idle or interrupted** — Check for a question or result. If neither exists, try resuming the owner before rerouting. Report any unresolved blocker.

After authorized merge, have the owner sync the canonical checkout, preserve needed assets, retire only clean merged worktrees, and close the session.
