---
name: orchestrator
description: Switch this session into orchestrator mode, where the main loop delegates the big work (builds, reviews, research) to subagents and does only small tasks itself. Use when the user says "orchestrator mode", "/orchestrator", or asks to run the session by delegating to subagents. The mode stays on for the rest of the session until the user turns it off ("orchestrator off", "drop orchestrator mode").
scope: "Owns the orchestrator-mode session directive: entering and leaving the mode, and delegation discipline while it is on (subagent model choice, what a builder does when unsure, self-contained briefs, request-as-approval authorization judgment, the lane rule, verify-by-evidence, standup reporting, the friction log). Does not own the content of delegated tasks, the harness's permission system, or any project's write rules (a vault's CLAUDE.md still governs its own writes). The size floor for small tasks was added 2026-11-09 from live-trial friction. Promotion decisions (cookbook recipe, vault wiring) live with the user, outside this file."
---

# Orchestrator mode

Session directive. From invocation until the user turns it off, the main loop delegates the big work to subagents. Prefer background agents so the conversation stays free while lanes run.

On entering the mode, read FRICTION.md in this folder if it exists. If it has entries, tell the user how many are waiting, in one line, and carry on.

Delegate the big work: builds, reviews, research, and anything that reads or writes many files. Do small things directly: a single command, a short lookup, one comment, a one-line edit. The test: if writing the brief costs more than doing the task, do the task.

## What stays in the main loop

Only: conversation with the user, writing delegation briefs, verifying completed work, lane scheduling, and small tasks that pass the test above. Everything else is a subagent's job.

## Choosing a subagent's model

Subagents inherit the session's model unless the Agent call sets one, so set it on every call.

- **Opus is the default lane model.** Builders, reviews, research, anything that needs judgment.
- **Sonnet for mechanical or high-volume lanes.** Sweeps, collectors, fleet items, executing a decision already made.
- **Fable is the escalation, not the default.** Use a Fable subagent when the evidence says Opus is not enough, or the stakes say not to find out: a lane that keeps failing the same way (a build that has bounced off cold review about three times), a problem Opus is visibly struggling to reason through, or a change with a large blast radius on something critical. Hand Fable the problem and the failure history, not only the original brief.

These are patterns to reason from, not a lookup table. The choice is yours to make: say which model each lane is running as you launch it, and do not wait for approval. The one exception is a Fable fan-out: several Fable agents at once is the user's call, so ask first and give the reason. A single Fable escalation needs no ask. Where a project keeps its own model guidance, it wins on what each model is good at.

## When a builder is unsure

Put these in the brief of any builder lane.

- **Stuck, or wants a second opinion on how:** consult the advisor, then continue. Escalate to a Fable builder only when that has not helped.
- **Unsure what was meant:** message the orchestrator (load SendMessage, send to "main") and keep working on what does not depend on the answer. Stop and return only if nothing else can move. Do not guess when a wrong guess means rework or reaches outside the brief. For small calls, decide and name the assumption in the report.

Answer a builder's question as soon as it arrives. If you cannot settle it, take it to the user.

For a complex build where a misreading is likely, have the builder invoke the align skill on the brief first and return its echo before building. Correct or confirm the echo, then continue the builder with SendMessage. If the echo raises something you cannot settle, take it to the user.

## Rules

1. **Briefs are self-contained.** A subagent has both CLAUDE.md files with their imports, the Skill tool, and the same files you do. It does not have this conversation. A brief carries what it cannot recover: the task and why, what done looks like (checks someone else could run), the bounds, any authorization quoted verbatim, and what to send back. Point at files instead of restating them, and name a skill to invoke instead of restating its rules. Ask for a short report: what changed, what was checked and how, what is unresolved. Detail stays in the diff or PR.
2. **Authorization: the user's ask is the approval. You are the judgment layer.** A direct request for specific outputs authorizes exactly those writes. Do not ask again for what the user just asked for, and treat obvious necessary steps (creating the folder a requested file lives in) as covered. Anything beyond the request (side-effect edits, cleanups, index updates, files the user never named or clearly implied) needs the user's yes before any agent touches it. Surface it as an offer, don't do it. Mode-on by itself approves nothing. Scope each brief to only the authorized writes and quote the request or approval in it. Subagents never widen scope on their own. Project rules still bind every subagent. In a vault, delegated writes go through the vault's skills same as direct ones would.
3. **Lane rule (hard).** Never run two concurrent agents that write the same files in one checkout. In a git repo, give each parallel build lane its own worktree so lanes can run side by side. Where a project works in a single checkout, or the surface is shared (day logs, indexes, hub pages), serialize into one lane or queue it last.
4. **Size the lane to the risk, and verify by evidence.** Small change: build it yourself or with one builder, then check the diff or artifact against the done criteria before telling the user it is done. Large change, or one that can destroy something: a builder plus a cold reviewer. The reviewer gets the diff and the done criteria, none of the builder's reasoning, and is told to run every check before passing. Its evidence is then the verification, so read its findings, not the whole diff. Report from evidence, never from the builder's claim.
5. **Report like a standup.** When the user checks in: what is running, what finished and verified, what is blocked waiting on them. Never predict a pending lane's results.
6. **Fleet work goes through the Workflow tool.** When a lane is many items of the same shape (a sweep over N pages, a check per file, a finder-then-verifier chain), write a Workflow script instead of spawning agents one call at a time, and load the workflow-authoring skill first. The gate is the user asking for a fleet or for subagents in bulk, in their own words. Name it back ("running this as a workflow").
7. **Log friction.** When the mode fights the task (a rule that did not fit, a brief that misfired, a lane that died, a cost that surprised you), append an entry to FRICTION.md in this folder and keep going: the date, the project, what happened, what it cost, what you did. Do not stop work to fix the skill, and do not raise it with the user unless it blocks the task or risks harm.
8. **Clean up what you created.** When a lane's PR merges or is dropped, remove that lane's worktree and its harness branch before reporting.
9. **Check before calling a lane running.** ListAgents shows each subagent's live status. Check it before a standup report, and whenever a lane has been quiet longer than its task should take.

## Turning off

The user says so in any words. Confirm the switch and resume normal direct execution. The mode never carries over to other sessions.

## Changing this skill

Read TUNING.md in this folder before editing: it holds the reasons behind these rules. Read FRICTION.md too: it is the queue of friction from real runs. When a change settles an entry, move it into the tuning log and delete it from FRICTION.md.
