---
name: breez-cs-workflows
description: "Use for anything about a Breez workflow (keep-current, or any other): running one (a scheduled task or routine whose prompt names it, or someone asking), planning one with a person (setting it up, or changing how it's done), making a new one, scheduling it, and the automations its runs write cards into."
---

# Workflows

**A workflow is work that keeps happening**, kept in the records as a record of the kind workflow: its folder holds
- **index.md:** what it's for, where it stands (its header: status, Schedule, Last run, Last result), the line that runs it, and its runs;
- **method.md, its Method:** how it's done, as the company's SOP for it: the goal, what's in scope, and every rule settled with the people it serves. The Method is the one place decisions about the workflow live, so each run follows the same ones, whoever runs it;
- **notes.md:** what its runs have learned here: a source's quirks, where things are kept, what tends to go wrong;
- **run-YYYY-MM-DD.md:** a page for each run;
- **its lanes** (automations), named `<workflow>/<lane>`, when its runs write cards of a kind that could go out on their own.

There are two ways to work on one: **running it**, in the background, and **planning it**, with a person.

## Running it

Someone's scheduled task or routine names it ("Run the Breez CS workflow <id>"), or someone asks. Often nobody is watching, so a run works from what's written and finishes on its own.
- **Start from what's written:** its index, its Method, its notes, and its last run's page.
- **Make its list first.** Before the work, list everything the Method puts in scope, from every system it could come from, so the list is complete rather than what one source shows. The run is done when every item on the list is covered, or its run page says why not.
- **Splitting the work across helpers:** give each a written scope, keep track of which scopes finished, and before finishing, restart whatever didn't, so that work stopped partway is done rather than reported.
- **When something isn't settled** by the Method or the notes, take the answer you'd recommend, say so where it shows, and list it on the run's page under "Open questions for the Method". The person who plans the workflow settles it there.
- **It ends with its run page:** what changed, what it couldn't settle and why, and its open questions, each said as plainly as it happened. Then bring its index up to date: its status, Last run, Last result, and the run in its list of runs. What the run learned that the next one should know goes into the notes.

## Planning it

When someone asks to plan a workflow, set one up or change how it's done, or a workflow's runs have left open questions, work it out with them. Planning ends in a Method they've agreed to; the runs carry it out.
1. **Look first.** Read just enough of the records and the company's systems to see the shape of the work: how much there is in each place, what the current Method and notes already settle, and the open questions its runs have left. Change nothing yet.
2. **Ask what that can't settle**, in as many rounds as it takes, each question with the answer you'd recommend and why, so a person can settle it in a click. Ask about what changes the work: what's in scope, what a field means, what good looks like, what to do when a source is missing. Where you have a question tool (AskUserQuestion in Claude Code), use it; elsewhere, ask in the chat.
3. **Propose the Method**, new or changed, with what changes from the last version, and the line that runs it.
4. **Save it once they agree:** the Method, the index's line, and the notes. Clear the open questions it settled from the run pages they came from.

A run can follow on from planning when they ask for one.

## Making one

Anything that should keep happening or stay current is set up to: you run only when a chat asks, so it becomes a workflow, or the report one keeps. Plan it with the person who asked (above), then write its index.md with its kind, its Method, and the line that runs it. A workflow runs on a schedule as a scheduled task in claude.ai or a routine in Claude Code, whose prompt only names it: set that up where you can, or say how. Because the prompt only names the workflow, an improvement to its Method reaches every run, whoever runs it.

## Its automations

When its runs write cards that should go out on their own, they go in lanes held to checks (the app calls a lane an automation, and so do you with people), which an admin can turn on so they go with no one's click: you may turn one off, never on. When you link a card that waits in an automation that's off, link the automation's page too: there the person sees every card like it, reviews them together, and an admin can turn it on.
