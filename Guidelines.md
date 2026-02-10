

Rules when working on Jira tickets and submitting pull requests.

---

## 1. Jira Tickets

- Every change **must have a Jira ticket**
- Assign the ticket to yourself before starting work
- Move the ticket to **In Progress** when you start
- If blocked, leave a message on the discord or bring it up during stand ups

---

## 2. Branching Rules

- **Never commit directly to `main`**
- One branch per Jira ticket

### Branch naming format

- `feat/JIRA-123-short-description`
- `fix/JIRA-123-short-description`
- `docs/JIRA-123-short-description`

---

## 3. While Working

- Keep commits small and focused
- Do not mix unrelated changes in the same branch
- Ensure the project builds and runs locally before pushing

---

## 4. Opening a Pull Request

- One pull request per Jira ticket
- PR title format:

  `JIRA-123: Short description`

- Make sure ticket number is in title

---

## 5. Code Review

- Make sure to ping someone relevant to review it first
- Address all review comments before merging
- Do not open a second PR for the same ticket
- Change Jira ticket to be **In Review**

---

## 6. Merging

- Merge after approved
- Move the Jira ticket to **Done** 

---

## 7. Documentation Rules

- If you change APIs, commands, telemetry, architecture, or setup steps:
  - Update documentation in the same PR or a linked PR
- Documentation-only changes still require a Jira ticket and PR

---

## 8. Incomplete Work

- Do **not** mark tickets Done unless fully complete
- Leave clear notes on the ticket if work is partial or handed off

---

## 9. Creating new Tickets

- Make sure ticket scope is achievable within one sprint
- Assign ticket to yourself or leave it unassigned for someone else
- Link related tickets if applicable
- Make sure to let the team know that you've created the ticket and is working on it

## Rule of Thumb

**One ticket → one branch → one PR → review → merge → close ticket**
