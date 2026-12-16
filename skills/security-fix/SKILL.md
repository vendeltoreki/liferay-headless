---

allowed-tools: [Agent, Bash, Edit, EnterWorktree, Glob, Grep, Read, Skill, Write]
argument-hint: "<batch slug | batch number | ticket keys> [--triage <directory>]"
description: Fix one batch of security vulnerability tickets planned by security-triage, from claiming the tickets to a pull request with one commit per ticket. Use when the user asks to fix, implement, or work a security batch, or names a batch from triage.md.
name: security-fix

---

# Fix a Security Batch

This skill takes one batch from a `security-triage` plan to one pull request. Each ticket in the batch gets a test that fails without the fix, the fix, and its own commit. Run it once per batch. Batches run in parallel in separate worktrees.

Ticket descriptions hold working reproductions. Read them, but never copy them into code, test names, test data, commit messages, the pull request, or a request to a service outside Jira. A test proves the behavior with values of its own, and is named after the behavior it checks, such as `testGetTitleEscapesProcessName`, never after the attack.

## Preconditions

- Claude runs from a `liferay-portal` checkout, and `upstream` points at the repository that the pull request targets. Every path below is relative to the root of that checkout.

- `gh` is authenticated, and Jira access works as described in `.claude/rules/jira.md`.

- A `security-triage` run planned the batch. Its output directory holds `triage.md`, and may hold a `batch-<NN>-<slug>.md` file with a deeper analysis.

## Input

`${ARGUMENTS}` names the batch as one of these:

- **A slug**, such as `staging-export-import-escaping-missing`, with or without the `security-triage-batch-` prefix.

- **A batch number** from the **Batches** table of `triage.md`.

- **Comma-separated ticket keys**, to fix tickets that no batch holds yet. They must still meet the batch limits of `security-triage`.

`--triage` names the `security-triage` output directory. The default is the newest `${HOME}/security-triage/<yyyy-MM-dd>` that holds a `triage.md`.

## Expected Output

- A branch named after the first ticket of the batch, in the worktree `liferay-portal-<first key>`, with one commit per fixed ticket.

- A pull request created by the `pr` skill, once the user approves it.

- A report, as described in **Report**.

## Workflow

### Resolve the Batch

1. Find the batch row in the **Batches** table of `triage.md`: its tickets, modules, fix sites, and size. Read the `batch-<NN>-<slug>.md` file of the same batch when there is one. Its fix sites and tests replace those of the row.

1. Search Jira for `labels = "security-triage-batch-<slug>"`. When the label is set, its tickets are the batch, and a ticket that the row names but the label does not has left the batch.

1. Fetch each ticket through the REST API: status, assignee, issue type, links, and description. Stop with the reason when a ticket is no longer **Open** and is not **In Progress** for the user, or when it now has a **Duplicate** link. Ask the user whether to go on without it.

1. Search for a fix already in review, as **Check the candidate's fix** in `security-triage` describes: `gh pr list --repo <owner>/liferay-portal --search "<KEY>" --state all` for each ticket, in the fork of the team that owns its fix site and in `brianchandotcom/liferay-portal`. Report any open pull request that changes the same fix site, and ask the user before going on.

### Set Up the Worktree

Fix each batch on a fresh branch from `upstream/master` in its own worktree, so that several batches can run in parallel and no batch builds on unrelated work.

1. Run `git fetch upstream master`.

1. When Claude already runs in `liferay-portal-<first key>` on the branch `<first key>`, use it. Otherwise create the branch with `git branch <first key> upstream/master`, unless it exists, and call `EnterWorktree` with the name `<first key>`. The `WorktreeCreate` hook checks out the existing branch and sets up the bundle, ports, and database of the worktree. Run the `worktree-status` skill with `status` and give the user the HTTP port.

1. When the branch already has commits of its own, read them. A commit that names a ticket of the batch means a previous run fixed that ticket. Skip it in **Fix Each Ticket**.

### Claim the Tickets

Claim every ticket of the batch before writing code, so that the next `security-triage` run leaves them out. For each ticket that is still **Open**:

1. Assign it to the user: look up their account ID with `GET /rest/api/3/myself`, then `PUT /rest/api/3/issue/<KEY>/assignee`.

1. List its transitions with `GET /rest/api/3/issue/<KEY>/transitions`, and apply the one whose target status is **In Progress**. `Bug` uses transition `61`, as in the `start-work` skill. `Regression Bug` may use another ID, so pick it by the target status, not by the ID.

Do not run the `start-work` skill itself. It creates a branch per ticket, while the batch shares one branch.

### Plan

For each ticket, read the description, the batch analysis, and the code on the branch, and settle:

- **Sink.** The `file:line` where the damage happens, traced from the entry point in **Steps to reproduce**. Check it against the code on the branch, since the line numbers in the triage refer to an older commit.

- **Fix.** The change at the sink or below it, so that every entry point reaching the sink is covered, and the precedent in the same code base when there is one. Prefer the remote service, the existing `ModelResourcePermission`, or the existing escaping helper over a new check.

- **Siblings.** The code with the same shape that the ticket's **Not tested** section or the same class names, such as a second import method next to the reported one. Fix them in the same commit.

- **Test.** The test that fails before the fix and passes after it, at the lowest level that reaches the sink. That is a unit test for pure logic such as escaping, and an integration test that runs as a user without the permission for a permission or binding check. Extend an existing test class of the module when one covers the class under change.

- **Deploy.** The modules to deploy before the test, and whether a module is in `portal-kernel` or `portal-impl`, which needs `ant deploy install-portal-snapshot` and a server restart.

Enter plan mode and present the plan, one section per ticket, with the estimated size of the batch. When the estimate is over about 400 lines, tests excluded, propose which ticket to leave for a later batch.

### Fix Each Ticket

Work through the tickets in the order of the plan. For each one:

1. **Test.** Write the test. Deploy the modules under test, run it, and confirm that it fails for the reason the plan names. When it passes on the unchanged code, the ticket may already be fixed, or the plan missed the path. Stop working on this ticket, and report it under **Not Fixed**.

1. **Fix.** Write the fix and the siblings. Deploy and run the test again until it passes. Run the other tests of the same test class as well.

1. **Format.** Run the `format-source` skill.

1. **Commit.** Commit the test and the fix together, following `.claude/rules/commit.md`, and its **Security Changes** section above all: the title names the classes and methods the change touches, as a routine change to the same code would, and the commit has no body unless it must link a precedent commit. Use the ticket's own key.

When a ticket cannot be fixed within the batch, because the test cannot reproduce it, the fix grows past the plan, or it needs a decision of another team, reset the files of that ticket, leave it out of the branch, and report it under **Not Fixed**. Go on with the rest of the batch.

### Create the Pull Request

1. Run the `pr-check` skill and fix what it reports.

1. Show the user the commits, the tests, and the tickets under **Not Fixed**, and ask whether to create the pull request. The `pr` skill pushes the branch, so never run it without this approval.

1. Run the `pr` skill. It turns on its security mode for these tickets, so the title and body of the pull request read like any other change to the same code, and it moves the tickets on.

### Report

Reply with:

- The branch, the worktree, and the pull request, when there is one.

- One line per fixed ticket: its commit, its sink as `file:line`, and its test.

- **Not Fixed.** One line per ticket left out of the branch, with the reason. Propose for each one either another batch or a comment on the ticket, and whether to move it back to **Open** and reassign it to **PT User Headless** (`6365999cf7ad721e785090ce`). Change nothing in Jira until the user confirms it.

- The Jira changes the run made: the assignments and transitions in **Claim the Tickets**, and those the `pr` skill made.
