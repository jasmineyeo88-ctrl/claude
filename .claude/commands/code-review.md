Review the current branch diff for bugs, security issues, and style problems.

Steps:
1. Run `git diff main...HEAD` to get all changes on this branch. If that fails (no `main`), try `git diff origin/HEAD...HEAD` or `git diff HEAD~1`.
2. Run `git log --oneline main...HEAD` to understand the scope of the branch.
3. Analyze the diff across these categories:

**Correctness**
- Logic errors, off-by-one mistakes, null/undefined dereferences
- Unhandled error paths or missing return values
- Race conditions or incorrect async/await usage

**Security**
- Injection risks (SQL, shell, HTML/XSS)
- Hardcoded secrets, tokens, or passwords
- Insecure use of eval, exec, or dynamic code
- Missing input validation at system boundaries

**Code quality**
- Dead code or unused variables
- Obvious duplication that should be extracted
- Misleading names or missing context where intent is non-obvious

Output format — group findings by file, one finding per line:
```
## path/to/file.ext
- [SEVERITY] line N: <description of the issue and why it matters>
```
Severity levels: `BUG` | `SECURITY` | `STYLE`

Only report genuine findings. If a section has nothing to flag, omit it.
End with a one-line summary: "X bugs, Y security issues, Z style notes."

After the summary, ask: "Would you like me to fix any of these? (yes/no/specify which)"
- If yes or specify: apply the fixes, then offer to commit using /commit-message
- If no: do nothing
