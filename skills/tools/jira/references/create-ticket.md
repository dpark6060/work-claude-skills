---
type: Runbook
title: "Jira: Create a New Ticket"
description: Phased workflow for creating a new ticket on the GEAR board, from gathering required fields to submission.
tags: [jira, ticket, workflow]
timestamp: 2026-07-15T00:00:00Z
---

# Jira: Create a New Ticket

Create a new ticket on the GEAR board. Follow each phase in order.

---

## Phase 1 — Gather Required Information

Collect the following before drafting anything. If the user has not provided a value, ask. Do not guess or omit required fields.

| Field | Required | Source |
| --- | --- | --- |
| Summary (title) | Yes | User |
| Issue type | Yes | User (Task / Bug / Story) |
| Description | Yes | User |
| Assignee | Yes | Default to yourself (`5d88bebcc7d4e30dc282e6e0`) unless told otherwise |
| Customer | Yes | User — must match a valid option (e.g. `"UWash - NACC"`) |
| Labels | Yes | Always include `"Hourly"` + the client name as a label (see label normalization note below) |
| Epic / parent | If given | User — accept as a ticket key (e.g. `GEAR-7595`) |
| Sprint | Auto | Query the active sprint (see Phase 2) |
| Acceptance Criteria | If given | Real field on GEAR — `customfield_11394` (textarea). Stored as ADF; pass a markdown string or an ADF doc, shapes in `gear-board-fields.md` |

Field ids, option ids, issue-type ids, and priority ids:
`~/.claude/skills/shared/tools/atlassian/gear-board-fields.md`. Do not restate them here.

**Label normalization:** For multi-word customer names, use the short form as the label (e.g. `"NACC"` not `"UWash - NACC"`). Check existing GEAR tickets for that customer to confirm the established label convention before creating. Check `.learnings/LEARNINGS.md` — confirmed label forms may already be recorded there.

**There is no Billable field on GEAR** (live createmeta, 2026-08-13 — all 24 create-screen
fields on Story and Task enumerated, none is billable). Billable-ness rides on the
`Hourly`/`Fixed`/`SOW` labels, which the Jira→Clockify sync consumes. Do not go hunting for
a billable field id.

---

## Phase 2 — Find the Active Sprint

Query the active sprint for the GEAR board before creating the ticket. Do not hardcode a sprint ID — sprints rotate quarterly.

Use `ATL__searchJiraIssuesUsingJql` with:

```text
jql: "project = GEAR AND sprint in openSprints()"
fields: ["customfield_10021"]
maxResults: 1
```

Extract the sprint `id` (integer) from `customfield_10021[0].id` on any returned issue. Use that ID when creating the ticket.

If no active sprint is found, omit the sprint field and note it to the user.

---

## Phase 3 — Draft and Confirm

Present the proposed ticket to the user before creating it:

> **Summary:** `<summary>`
> **Type:** `<type>`
> **Assignee:** Parker
> **Customer:** `<customer>`
> **Labels:** `<labels>`
> **Sprint:** `<sprint name>`
> **Epic:** `<epic key>` (if provided)
> **Description:**
>
> ```text
> <description>
> ```
>
> *Create this ticket, or would you like to change anything?*

Wait for explicit approval before proceeding.

---

## Phase 4 — Create the Ticket

```text
ATL__createJiraIssue(
    cloudId="flywheelio.atlassian.net",
    projectKey="GEAR",
    issueType="<type>",            # confirmed 2026-11-04 (was issueTypeName); see log below
    summary="<summary>",
    description="<description>",
    contentFormat="markdown",
    assignee="<accountId>",        # confirmed 2026-11-04 (was assignee_account_id); see log below
    parent="<epic key>",           # omit if no epic given
    assignToSprint="<sprint id>",  # not customfield_10021 in additional_fields: the tool sends ["<id>"] and Jira 400s (2026-11-01)
    additional_fields={
        "customfield_10108": [{"value": "<customer name>"}],
        "labels": ["Hourly", "<client label>"]
    }
)
```

**Parameter-name log.** The Atlassian MCP renames `createJiraIssue` parameters without
notice. When a create fails on an unknown parameter, find the working name, update the call
above, and add a row here. Newest first.

| Confirmed | Parameter now | Previously | Notes |
| --- | --- | --- | --- |
| 2026-11-04 | `issueType` | `issueTypeName` | GEAR-41935 created first try |
| 2026-11-04 | `assignee` | `assignee_account_id` | GEAR-41935; value is still the accountId |
| 2026-11-01 | `assignToSprint` | `customfield_10021` in `additional_fields` | the field path sends `["<id>"]` and Jira 400s |

**Formatting the description:**

- Always pass `contentFormat: "markdown"`
- Use blank lines between paragraphs — do not use `\n` escape sequences
- Use `**bold**`, `` `code` ``, `- bullet`, and tables as needed
- Headings (`##`) are fine for multi-section descriptions
- Don't nest `**bold**` inside a code span — the asterisks print literally

**Writing the description: `Skill(write-for-human)`, Docs mode, Jira ticket description
channel** (the user can name another mode in the prompt).

---

## Phase 5 — Confirm and Link

After creation, report back:

- The new ticket key (e.g. `GEAR-11710`)
- The direct URL: `https://flywheelio.atlassian.net/browse/<key>`

If the user is on a branch that maps to the new ticket, note they can update their branch or link
the ticket manually.

---

## Flywheel Conventions

1. Assign the ticket to the current user unless specified.
2. Ticket Types:
    - "Story": Tickets that require coding or an MR
    - "Task": Non-coding, non-MR work (e.g. create tech spec)
    - "Spike": An investigation to be carried out for information gathering.
3. Ticket name (summary) take the convention: `<EpicNickname>-<OptionalNumber> <Summary>`
    Create a short nickname for the epic and if multiple related tickets are created
    where order is important add a number.  The number is not necessary.

    Good:

    ```text
    # Two related tickets with a clear order:
    SesSplit-1 Create Manifest
    SesSplit-2 Update Parser

    # Ticket with no required order:
    SesSplit remove default content from readme.md
    ```

    Bad:

    ```text
    # Tickets with no required order with unnecessary numbers:
    SesSplit-1 Update Readme
    SesSplit-2 Update Contributing
    SesSplit-3 Update flywheel-sdk
    ```

4. always attach the tickets to the current active sprint.
