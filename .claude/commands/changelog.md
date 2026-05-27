Update CHANGELOG.md with commits since the last release.

Steps:
1. Run `git tag --sort=-version:refname | head -5` to find recent release tags.
2. If tags exist, run `git log <latest-tag>..HEAD --oneline` to get commits since that release. If no tags exist, run `git log --oneline` and note that this is the first changelog entry.
3. Read the existing `CHANGELOG.md` if it exists to match its format. If it doesn't exist, create it using the Keep a Changelog format (https://keepachangelog.com).
4. Parse each commit message:
   - Extract the Jira ticket ID if present (e.g. `PROJECT-123: ...`)
   - Categorize as: **Added**, **Changed**, **Fixed**, **Removed**, **Security**, or **Deprecated**
   - Categorization hints: new features → Added; refactors → Changed; bug fixes → Fixed; deletions → Removed; security patches → Security

5. Ask: "What version number is this release? (e.g. 1.2.0)" and "What is today's release date? (default: today)"

6. Draft a new changelog section:

```markdown
## [1.2.0] - 2026-05-27

### Added
- PROJECT-123: Description of new feature

### Fixed
- PROJECT-456: Description of bug fix

### Changed
- Description of change
```

Show the drafted section and ask: "Update CHANGELOG.md with this? (yes/no/edit)"
- If yes: prepend the new section after the `# Changelog` header (or create the file), then ask: "Commit this changelog update? (yes/no)" — if yes, stage and commit with message `PROJECT-XXX: Update CHANGELOG for vX.Y.Z` (use the highest Jira ticket from the release, or ask if unclear)
- If edit: ask what to change, regenerate, then ask again
- If no: do nothing
