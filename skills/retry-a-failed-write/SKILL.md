---
name: retry-a-failed-write
description: "WHAT: what to do after a CartON write was refused or failed, without writing a thing twice. WHEN: add_concept or an observation answered with an error, or a concept isn't there after a write."
---

# After a write that failed

Read the first line of the answer. It says what was wrong.

| it says | do |
|---|---|
| `STASHED` | what you gave is kept. Call `add_concept` again with the same name and only what was missing. What you gave before is added to it, so to correct something wrong give `clear_stash=True` and send the whole again. Properties aren't kept: send them again |
| the concept already says something | nothing was written. `edit-strings-in-carton` |
| a field is missing, or not one of a list | nothing was written. Send it whole, mended |
| the CartON is full, or its disk is | nothing was written. Tell the person; the answer says what makes room. Delete nothing without asking |
| it could not do that, or the graph is away | stop, tell the person, and try once more later |
| a contradiction | nothing was written. Take out the `is_a` that can't be true beside the others |

**No error, and it isn't there?** A write is queued. Wait a few seconds and ask by its exact name: CartON writes names as `Title_Case_With_Underscores`.
An answer to a later write also tells of one that was refused on the way in.

**Before you send anything again, look.** It may stand there already.

An answer that only says what is missing is no failure: the concept was written (`soma-help`).
