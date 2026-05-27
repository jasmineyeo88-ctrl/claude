Generate a pull request title and description from the current branch's commits.

Steps:
1. Run `git branch --show-current` to get the branch name.
2. Run `git log --oneline main...HEAD` (fall back to `origin/HEAD...HEAD` if needed) to list all commits on this branch.
3. Run `git diff main...HEAD --stat` to get a file-change summary.
4. Extract the Jira ticket ID from the branch name (e.g. `feature/PROJECT-123-login-flow` → `PROJECT-123`). If not found, check commit messages. If still not found, ask: "What is the Jira ticket ID? (or press Enter to skip)"
5. Identify the primary purpose of the branch from the commits and diff.

Output a PR title and body in this format:

---
**Title:** `PROJECT-123: <concise summary under 70 chars>`

**Body:**
```
## Summary
- <bullet: what changed and why>
- <bullet: ...>

## Jira
[PROJECT-123](https://yourcompany.atlassian.net/browse/PROJECT-123)

## Test plan
- [ ] <manual step to verify the main change>
- [ ] <edge case or regression to check>

## Notes
<optional: migration steps, env var changes, deployment notes>
```
---

Rules:
- Title: imperative mood, capitalize after colon, no trailing period
- Summary bullets: explain the WHY, not just WHAT
- Keep test plan actionable — steps a reviewer can actually run
- Omit the Notes section if there's nothing notable

After displaying the title and body, ask: "Post this as a PR? (yes/no/edit)"
- If yes: use the GitHub MCP tool `mcp__github__create_pull_request` to post it — confirm the base branch first ("Merging into `main`?")
- If edit: ask what to change, regenerate, then ask again
- If no: do nothing
