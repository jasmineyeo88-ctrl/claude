Generate a conventional commit message for the current staged changes.

Steps:
1. Run `git diff --cached` to see what is staged. If nothing is staged, run `git diff HEAD` to check unstaged changes and let the user know they may need to stage first.
2. Run `git log --oneline -5` to learn this repo's commit message style and conventions.
3. Analyze the diff: identify the type of change (feat, fix, refactor, docs, test, chore, style, perf, ci, build), the scope if obvious, and summarize the intent.
4. Output a commit message following the Conventional Commits format:

```
<type>(<scope>): <short summary under 72 chars>

<optional body: explain WHY, not WHAT — one paragraph, wrap at 72 chars>

<optional footer: BREAKING CHANGE: ..., Closes #123, etc.>
```

Rules:
- Use imperative mood ("add", not "adds" or "added")
- Subject line: lowercase after the colon, no trailing period
- Body: only include if the change needs explanation beyond the subject
- If multiple logical changes are staged, note that and suggest splitting

After outputting the message, ask the user: "Commit with this message? (yes/no/edit)"
- If yes: run `git commit -m "<message>"` using a HEREDOC to preserve formatting
- If edit: ask what to change, then regenerate
- If no: do nothing
