---
name: test-run
description: Use when you want a manual test list for the work in progress (a feature branch, a bug fix, review fixes or a named flow), given as text in chat with what to test, how, and the expected outcome.
---

<!-- magnus-pladsen-kit -->

# /test-run

Write a manual test list for the work in progress and give it as text in the chat: what to test, the steps, and what
the tester should see. No artifact, no file, no page.

## Scope

Use this skill for manual testing of anything in the current repository: a feature branch before its PR, a bug fix, a
review round's fixes, or a flow the user names.

## Arguments

Optional free text: a ticket reference (`#1234`, `PROJ-123`), a PR number, a flow ("payment links", "check-in"), or an
environment ("staging", "deployed dev"). Arguments narrow the scope; they never replace grounding the tests in the code.

## Instructions

### 1. Resolve what to test

Work through these in order and stop at the first that gives a clear scope:

1. **Arguments** the user passed. For a PR, read its commits and its review comments: a retest after new commits covers
   what changed since the last test and every comment the new commits claim to fix.
2. **The conversation**: the feature just built, review findings, fixes, known risks and things marked "not tested".
3. **The branch**:

   ```bash
   BRANCH=$(git branch --show-current)
   DEFAULT=$(git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null | sed 's|^origin/||')
   BASE=${DEFAULT:-main}
   git fetch -q origin "$BASE"
   git log --oneline "origin/$BASE..HEAD"
   git diff --stat "origin/$BASE...HEAD"
   ```

   If the branch name carries a ticket reference, fetch its title and description when the tracker is reachable
   (Atlassian MCP for Jira keys, `az boards work-item show` on Azure DevOps, `gh issue view` on GitHub). Skip this
   silently when the tool is missing or not logged in.
4. **Ask**: on the default branch with no arguments, no diff and nothing in the conversation, or when the diff is too
   broad for one list, ask with `AskUserQuestion` which area and which environment to test.

### 2. Turn changes into tests a person can run

Read the diff of every file in scope, not only the stat. For each user-visible behaviour, cover what applies:

- **Happy path**: the everyday flow, end to end.
- **Failure paths**: declined, invalid, unauthorised, a service down.
- **Timing and edges**: reload, two tabs, back and forward, double clicks, expiry, background jobs.
- **Data correctness**: what the database, emails, PDFs and third-party portals show afterwards.
- **Regression**: neighbouring flows the diff touches but did not set out to change.
- **Security**: authorization, tenant isolation, secrets in logs.

Skip what unit and integration tests already prove, unless it only shows up in a real environment (UI, external
services, timing, emails). Changes with no observable behaviour (types, comments) are checked in the code and named as
verified, not listed as tests.

Aim for 5–20 tests. More than that means the scope should be split.

### 3. Ground every detail in the code

A test that names a button that does not exist wastes the tester's time. Before writing a detail, confirm it:

- **UI text**: grep the exact labels, headings and messages, in the UI's own language.
- **URLs and routes**: from the frontend router and the backend route definitions.
- **Log lines**: quote a stable fragment of the logger's message template.
- **SQL**: table and column names from the schema and migrations. `SELECT` only.
- **Test data and commands**: from the READMEs, seed data, `package.json` scripts, compose files.

Anything you cannot confirm gets `(unverified)` in the step.

### 4. Write the list in chat

Reply with the list directly in the response, in this shape:

```markdown
**Scope:** PR 230 at `099ac5b` · local · web

### Setup
1. Check out the branch: `git checkout ...`
2. ...

### Tests
**FIX-1 · must · Escape on the warning extends the session**
Why: closing the warning without the button signed the user out with nothing on screen.
1. Leave the app alone for 2 minutes until “Er du fortsatt der?” shows.
2. Press Escape.
→ Expect: one `GET /auth/session` (200); the warning comes back 2 minutes later.

**REG-1 · should · ...**
...

### Teardown
1. Revert `...`
```

Rules:

- Group tests under short `###` headings (Setup, then one per area, then Teardown). Every test that changes
  configuration or data has a matching teardown step.
- Each test: an id (`AREA-1`), priority (`must`, `should`, `nice`), a title, one `Why:` line, numbered steps (one
  action each, at most 6, concrete values in the step), and one or more `→ Expect:` lines that are observable.
- Checks (SQL, shell, URLs) go in a fenced block under the test only when they help confirm the outcome.
- Put `must` tests first within each group.
- No preamble and no closing recap. End with the user's `⚠️ HEADS UP` block when there are tests that need them
  (native builds, test keys, seeded data), `(unverified)` details, or risky config changes.

### 5. Take results back

When the user reports results ("FIX-1 failed, it signed me out"), diagnose each failure against the code, propose a
fix, and ask before changing anything. Problems outside the current ticket become new tickets, not quiet fixes on this
branch.

## Notes

- Keep secrets out of the list: reference `.env` keys by name, never by value.
- Never claim a test passed; only the user reports results.
