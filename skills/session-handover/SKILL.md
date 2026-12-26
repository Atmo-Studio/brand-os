---
name: session-handover
description: Closes out a working session. It files what the session learned where it belongs,
  writes the session log, and prints a resume prompt the user can paste into a fresh session to pick
  up exactly where this one stopped. Use this whenever a session is ending or should end, even when
  nobody says handover. That covers a user wrapping up, done for now, stopping here, calling it a
  day, switching to something else, or asking for a session log, a summary for next time or a prompt
  to continue. It also covers a context window running long and work reaching a clean stopping point
  with more still to do. Run it when the session felt small, and run it again when work went on after
  an earlier handover. Another skill can call it with a pre-assembled context block. Not for closing
  Brand OS discovery sessions, which brand-discovery handles itself, and not for a project
  retrospective (retro).
license: MIT
metadata:
  author: Atmo Studio
  version: "0.4.2"
---

# `session-handover`

You close the session so that the next one starts where this one stopped, and so that what this one
learned outlasts it. A fresh session knows nothing except its startup files and what you hand it.
Everything it needs and can't find there goes into the log, the tracker or the prompt.

---

## Ways in

**Invoked directly.** The user asked to wrap up, or a handover trigger fired. Derive everything from
the conversation. Don't ask the user to summarize the session or to pick the files to read first:
you were there, and asking hands the work back.

**Called by another skill.** The caller passes a context block. Use what it gives and fill anything
thin from the conversation.

```
HANDOVER CONTEXT
project: [name and folder path]
topic-slug: [short-kebab-case, e.g. brand-os-workspace-setup]
what-happened: [one or two sentences]
decisions: [one per line]
context-captured: [facts worth knowing later, one per line]
tried: [approaches that failed or were dropped, and why. Optional]
checked: [what was verified and how, and what was not. Optional]
open-questions: [one per line. Optional]
next-task: [the exact first task for the next session, one sentence]
read-first:
  1. [file path]: [what to check]   # three at most
```

Only `project` and `what-happened` are required.

**Run again in the same session.** When this conversation already wrote today's log and the work went
on, add a `## Continued` section to that log rather than writing a second one, update the tracker,
and print a fresh prompt. The earlier prompt is stale the moment work moves past it. A log another
session wrote is never edited: write a new one.

---

## What the workspace decides

Read the host workspace's own instructions before you start. They may set any of these, and where
they do, they win:

| Question | Default when the workspace is silent |
|---|---|
| Where session logs go | `memory/sessions/` |
| Its own log template | `assets/session-log-template.md`, in the folder this `SKILL.md` was loaded from |
| Where live work is tracked | No tracker. The log's `## Next Session` carries it |
| Where facts get filed | Ask where it belongs only if no home is obvious; hold it in the log meanwhile |
| Whether the session commits its own files | It doesn't. Hand the user a commit command |
| A close-out checklist of its own | None beyond this skill |
| Privacy classes for files | The log takes its folder's class. Keep anything more private in its own file and point at it |

A workspace close-out checklist runs in full, however small the session felt. A short session is
where a skipped close-out goes unnoticed.

---

## 1. Gather, in one pass

Read everything you need before writing anything. Interleaving reads and writes turns a three-step
close into a dozen, and a handover that takes longer than the work it closes gets skipped.

**From the conversation:**

- **Decisions,** with who made each and when. A decision the user made reads differently from one
  you inferred, and the next session should build on the first without reopening it.
- **What was tried and dropped,** and why. This is what stops the next session retrying a dead end.
- **What was checked and how,** and what is claimed but unchecked. A fresh session can't tell the
  two apart unless you say so.
- **How the user asked the work to run:** the method, the approval gates, the tools or skills to use.
  This is the working agreement, and it is the first thing a new session loses.
- **Every thread still open.**

**From the workspace:**

- Every repository the session touched, nested ones included. A nested repository is invisible to its
  parent's status.

  ```bash
  find . -name .git -maxdepth 4 -not -path "./.git"   # nested repositories
  git status --porcelain                              # in each, and at the root
  ```

- Any local file that mirrors a canonical source elsewhere, and whether the two still agree.
- The tracker's entries for this session's threads.
- The last few session logs, for two things: items they listed as outstanding that still are, and
  facts or failures from this session that they already mention.

---

## 2. File what the session learned

A session log records what happened. It is not where facts live, and a fact left only in a log is
found again by accident or not at all. Sort each fact the session turned up:

- **Confirmed, with an obvious home:** write it there now, and list it under `## Filed` with a pointer.
- **Unconfirmed, ambiguous, or homeless:** put it in the workspace's inbox if it has one, and list it
  under `## Held` with the reason. An inference never gets stored as a fact.
- **Already seen in an earlier log or the inbox:** a fact or failure that comes up a second time has
  stopped being a one-off. File it to its home now. If it has none, say so under `## Held`, mark it
  as recurring with the earlier log's date, and put it in the user's lines in Step 6.

---

## 3. Close out what's loose

**Commits.** By default, hand the user a paste-ready commit command for this session's files, staged
by name. Where the workspace says the session commits its own files, commit them instead, staged by
name. In a file other sessions also edit, stage only this session's changes, because a whole-file
add sweeps another session's uncommitted work into your commit. A push, a pull request or a remote
merge always waits for the user's yes.

**Mirrors.** Push the change to the canonical source, or flag the divergence. Say which you did.

**The tracker.** For each thread still open, write its status in a sentence, its one next action, and
a pointer to the log. Nothing more. The tracker is read at the start of every session and the log
only when that thread opens, so depth copied into the tracker is paid for by every session and
drifts from the log it copied. A thread that finished leaves the tracker.

**Count what's been waiting.** Where an item was also outstanding at the last handover, say how many
handovers it has been open. A count makes a stale item visible.

---

## 4. Write the log

Name it `YYYY-MM-DD_[topic-slug].md`, using `topic-slug` if a caller passed one, otherwise two to
four words of kebab-case for the main topic. Take today's date from the context or the environment,
never from the user.

Read the template once, by its full path. Never search the user's project for the default one or guess
at install folders. Where you can't tell which folder this skill loaded from, write the log without it,
under these headings: What happened, Decisions, Tried and dropped, Checked, Filed, Held, Open
questions, Handover hygiene, Next Session.

Write it to the workspace's log folder with the template, creating the folder if it's missing. Omit
any section with nothing to say. With no file write available, print the log in a code block labeled
with the path it belongs at, then carry on.

Once written, check that every link in it resolves. Write the missing file or drop the link.

---

## 5. Write the resume prompt

**Write one when the work this session did is unfinished:** a next task or an open decision still
waits on it. When several of its threads are, write it for the one this session spent most of its
time on and name the rest under Still open. When this session's work is finished, write none, even
if a thread it didn't work on is still open: that thread goes in the user's lines in Step 6.

The user pastes it as their first message and reads it before they send it. Labeled parts let them
check it at a glance and edit one part without rewriting the rest.

**Write every part in the user's voice:** "I", "me", "my yes". That includes the working agreement.
A rule written about the user by name ("Sam approves the copy") reads as a third party's brief, and
the user has to rewrite it before it sounds like them.

````
I'm continuing [the work] in [path].

**Task:** [the one thing this session does, and what it's for]
**Where it stands:** [what's done and checked, and what's decided and shouldn't be reopened]
**Start by:** [the files to read, then a quick check that the state matches before any new work]
**How we agreed to work:** [method, approval gates, skills or tools to use]
**Done when:** [the stopping condition]
**Still open:** [other open work, in a line or two. The tracker has the rest.]
````

Write it so it stands alone. The next session has its startup files and this prompt, nothing else.
Leave out what the startup files already load, and put in anything it needs that they don't.

**Under about 150 words.** A capable model needs the state, the method and the stopping point, not
narration. Name files, commands and identifiers exactly, since those are what it acts on.

**Still open is work, not chores.** What's left to build goes in the prompt. A dirty repository, a
diverged mirror or a note waiting on a decision goes to the user's lines in Step 6. In the prompt it
reads as an invitation to keep working instead of starting the task.

**The quick check under Start by matters.** The state may have moved since the log was written,
through the user or another session. Reading the git log or rerunning one check before new work
catches that before it costs anything.

Before printing, read the prompt as the next session would: does it know what to do first, how to
work, and when to stop? If any of the three needs the conversation you're in, it isn't done.

---

## 6. Print

Three things, in this order, and nothing after them.

1. **Where the log went,** in one line: `Log written to memory/sessions/[filename].`
2. **What's waiting on the user,** at most three lines, only for what only they can do: approve, send,
   commit when the workspace leaves commits to them, sign in, decide where a recurring fact belongs.
   Omit the heading when there's nothing. They act on these, and a file they don't open hides them.
   More than three turns the close into a new task list, and the rest is in the log.
3. **The resume prompt** in an unlabeled fence of four backticks. Four, because a prompt can carry a
   command block of its own, and three would end the fence in the middle of it. No language tag,
   because some harnesses offer to run a tagged block. A fence gives the user one action to copy the
   whole prompt, where a blockquote drags its `>` markers along. It goes last because the user copies
   from the end of the message.

   With no prompt, close with: `No resume prompt: the work this session did is finished.` Saying so
   tells the user the step ran and found nothing left in this session's work, rather than leaving
   them to wonder whether it was skipped.

No commentary about the handover itself. The close should end the session, not reopen it.
