Generate a Jira-prefixed commit message for the current staged changes.

Steps:
1. Run `git diff --cached` to see what is staged. If nothing is staged, run `git diff HEAD` to check unstaged changes and tell the user they may need to stage first.
2. Run `git log --oneline -5` to learn this repo's commit message style.
3. Check the current branch name (`git branch --show-current`) — extract the Jira ticket ID if present (e.g. `feature/PROJECT-123-some-description` → `PROJECT-123`).
4. If no ticket ID is found in the branch name, ask the user: "What is the Jira ticket ID for this change? (e.g. PROJECT-123, or press Enter to skip)"
5. Analyze the diff and summarize the intent in imperative mood.
6. Output a commit message in this format:

```
PROJECT-123: <short summary under 72 chars>

<optional body: explain WHY, not WHAT — one paragraph, wrap at 72 chars>
```

Rules:
- Subject line format: `TICKET-ID: summary` — capitalize the summary, no trailing period
- Use imperative mood ("Add", not "Adds" or "Added")
- Body only if the change needs explanation beyond the subject
- If multiple logical changes are staged, note that and suggest splitting

After outputting the message, ask: "Commit with this message? (yes/no/edit)"
- If yes: run `git commit -m "<message>"` using a HEREDOC to preserve formatting
- If edit: ask what to change, then regenerate
- If no: do nothing
