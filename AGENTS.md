# AGENTS.md

Test: none, the files are Markdown | Before you commit: preview the page

This repository has the profile page of the osapi-io organization and its
community health files: the code of conduct, the security policy and the AI
policy. Read [README.md](README.md) first. Its section Change the profile page
tells how to change the page. This repository has no code, no CONTRIBUTING.md
and no tools to run. Thus this file has only the shared sections that apply to
it. They apply to each coding agent.

## Where the rules come from

The rules of the organization are in the
[osapi-io constitution](https://github.com/osapi-io/specs/blob/main/CONSTITUTION.md).
The design pages are in [osapi-io/specs](https://github.com/osapi-io/specs). If
a rule here and a design page do not agree, obey the design page. Say that they
do not agree.

The decisions of the organization are ADRs in
[adr/ of specs](https://github.com/osapi-io/specs/tree/main/adr). Read the ADRs
of an area before you change or review it. An accepted ADR is settled. If you do
not agree with it, write a note that proposes a new ADR.

Build each concept one way everywhere. A change deletes what it makes
unnecessary, in the same change.
[Design](https://github.com/osapi-io/specs/blob/main/CONSTITUTION.md#design) in
the constitution has the rules.

## Track work in issues

Work that you agree to do later is an issue in the repository where the change
goes. A problem that you find during a different change is also an issue. Open
the issue when you agree to the work or find the problem. Before you open it,
look for an issue that has the work.

An independent agent checks your findings before you open the issue or start the
work. Use a new agent, not a fork, because a fork has your context. Give it the
goal, the files and your list. Do not give it your reasons. The agent finds what
the list does not have or has incorrectly. It measures each claim with a
command. Decide which of its findings are valid. Change the list. Send the list
to the agent again for a review. Stop when the agent approves the list, or after
three rounds. Then open the issue or start the work. Write the rounds of the
check in the body of the issue or of the pull request. Write each finding that
is still open there too. A finding of a reviewer does not need this check,
because the reviewer is an independent agent.

Your task list, your memory and the text of the session are not records. They
stop when the session stops, and nobody else can read them. Use a task list only
for the steps of the change that you do now. Each item that is not done when the
change merges becomes an issue, or you delete it.
[Tracking](https://github.com/osapi-io/specs/blob/main/CONSTITUTION.md#tracking)
has the rule.

## Commit trailer

When an agent writes a commit, end the commit message with a trailer that names
the agent. Use the trailer that the documentation of the agent gives.
