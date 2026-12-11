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

More than 25 items means the scope should be split.

### 3. Ground every detail in the code

A test that names a button that does not exist wastes the tester's time. Before writing a detail, confirm it:

- **UI text**: grep the exact labels, headings and messages, in the UI's own language.
- **URLs and routes**: from the frontend router and the backend route definitions.
- **Log lines**: quote a stable fragment of the logger's message template.
- **SQL**: table and column names from the schema and migrations. `SELECT` only.
- **Test data and commands**: from the READMEs, seed data, `package.json` scripts, compose files.

Anything you cannot confirm gets `(unverified)` in the step.

### 4. Write the list in chat

Split the tests into numbered groups that the tester runs in order: group 1, then group 2, and so on. A group is
one sitting: one user, one place in the app, one flow. Each group starts by saying who to be and where to start,
so the tester never has to guess.

```markdown
**Test:** PR 230 · local · http://localhost:8085

### 1. Invite staff
**User:** `dev.lege` (klinikkadmin) · **Start:** Staff in Dev Klinikk Oslo

1. Click "Invite staff", leave "National ID number" empty, click "Create invitation link".
   → Error under "National ID number", no link.
2. Enter `01819010001` and click again.
   → The link shows with "Works for 24 hours…".

### 2. Read-only staff
**User:** `dev.behandler3` (behandler) · **Start:** Staff in Dev Klinikk Bergen

1. ...

### 3. Clean up
1. ...
```

Rules:

- Groups are `###` headings, numbered in the order to run them, with a short name for what they cover.
- The first line under each heading is always **User:** (sign-in name and role, or "signed out") and **Start:**
  (the page, URL, clinic or workspace). Add **Needs:** when the group needs something else (test BankID, a link
  from an earlier group, a blocked request). Never leave the tester to work out who to sign in as.
- A new user, a new workspace or a new flow starts a new group. Order the groups so each one can use what the
  earlier ones made (a link, an invitation).
- Inside a group: a numbered list starting at 1, one action per item, one line, with concrete values (URL, text to
  type, button). What the tester should see goes under the item as one `→` line; setup items have none.
- A check that needs a command (SQL, shell) gets it in a short fenced block under that item.
- No ids, no priorities, no `Why:` lines.
- The last group is the clean-up, when something was changed.
- Aim for 3–7 groups and up to 25 items in all. No preamble and no closing recap. End with the user's
  `⚠️ HEADS UP` block only for what the tester must know before starting (native builds, test accounts, groups
  that can't run locally, `(unverified)` details).

### 5. Take results back

When the user reports results ("4 failed, it signed me out"), diagnose each failure against the code, propose a
fix, and ask before changing anything. Problems outside the current ticket become new tickets, not quiet fixes on this
branch.

## Notes

- Keep secrets out of the list: reference `.env` keys by name, never by value.
- Never claim a test passed; only the user reports results.
