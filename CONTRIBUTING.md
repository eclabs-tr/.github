<!-- ECLABS — emirclskn -->
# Contributing to ECLABS repositories

These rules apply to every person and every coding agent (Claude Code, Codex and others). Project-specific rules live in
each repository's `CLAUDE.md` / `AGENTS.md` and take precedence where stricter.

1. **Branch, never push to production.** Create a branch from the current production branch (`feature/…`, `fix/…`,
   `security/…` or the project's own prefixes) and open a pull request. Direct pushes to the production branch are
   blocked for everyone.
2. **Checks must pass.** CI, tests and the security gate must be green. Never disable or bypass a failing check.
3. **Code owner approval.** Production merges require the code owner's review. An approval covers only the reviewed
   commits; new commits dismiss it and require a new review. Approving one change is not permission for the next.
4. **Merging, deploying and production migrations** are done only by the release owner, never by an agent on its own.
5. **Signed commits.** Commits must be signed with a key registered on the author's GitHub account.
6. **No secrets in Git.** Use the platform's secret stores. Never use another person's credentials or tokens.
7. **Previews are isolated.** Preview environments use test data and test credentials and never contact real customers.
