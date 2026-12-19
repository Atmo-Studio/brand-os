# Session log template

The shape of a session log. Omit any section with nothing to say rather than filling it with
placeholder text, and don't add sections of your own. Where the host workspace defines its own
template, that one wins.

A log is written once. Adding to it later in the same session is fine, under `## Continued`. A later
session writes a new log.

---

    # Session: YYYY-MM-DD, [Topic]

    **What happened:** [One or two sentences.]

    ## Decisions
    [One per bullet, with who decided and when: "(user, YYYY-MM-DD)" for the user's calls. Give the
    reason where it isn't obvious. Written so a later session builds on them rather than reopening
    them.]

    ## Tried and dropped
    [Approaches that failed or were rejected, and why, so the next session doesn't retry them.]

    ## Checked
    [What was verified, and how: the command, the test, the page looked at.]
    **Not checked:** [What is claimed or assumed but wasn't verified.]

    ## Filed
    [Facts this session learned, each with where it now lives: "Fact. → path/to/file.md §Section".]

    ## Held
    [Facts not filed, each with why (unconfirmed, no obvious home, waiting on the user) and where it
    waits. Mark one that an earlier log already mentions: "(recurring, also YYYY-MM-DD)".]

    ## Open questions
    [Unresolved items. Carry forward what is still live from the last log, drop what resolved or
    went stale.]

    ## Handover hygiene
    [What the close-out couldn't finish: dirty repositories with the paste-ready commit command, or
    what was committed if the workspace has the session commit; mirrors that diverged; anything still
    waiting from earlier handovers, with how many handovers it has been open.]

    ## Next Session
    [Only when a thread is left open.]

    **Project:** [name and path]
    **Pick up at:** [one sentence, the exact next task]
    **Read first** (three at most):
    1. [file]: [what to check]
    2. [file]: [what to check]

    ````
    [The resume prompt, exactly as printed. Shape and rules: SKILL.md, Step 5.]
    ````

    ## Continued
    [Only when the same session ran the handover again. What changed since the first handover,
    in the sections above that moved, then the new Next Session.]
