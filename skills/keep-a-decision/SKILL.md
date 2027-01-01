---
name: keep-a-decision
description: "WHAT: keeping a decision or an insight from a conversation in the person's CartON, with its reason. WHEN: the person decides something, corrects something, or says a thing worth having in a later conversation."
---

# Keep a decision

1. **Look whether it is there**, or one it changes.
2. **Name it by its subject:** `Design_<Subject>` or `Decision_<Subject>`, never the date.
3. **Write it** with `add_concept`: `is_a` `Decision` (or the kind the person uses), `part_of` the project it is about, `instantiates` the pattern it follows,
   `produces` what it settles. The description says what was decided and **why**, in the person's own terms. `text_said_by` in `properties` says that it is theirs.
4. **Link what it touches** in `relationships`: `refines`, `depends_on`, `contradicts`. What was decided against is worth a sentence too.
5. **Where it changes an earlier one:** under the same name, write it with `desc_update_mode="replace"`, which keeps the old text, and take away what the old one
   `produces` with `remove_relationship`. Under a name of its own, write it first, then `mark_invalid` the old, `instead` the new, `why` what changed.
6. **Add it to the project's collection** (`build-and-activate-a-bundle`).

Tell the person in one line what you kept and under which name.

Keep what was decided, not what was only said aloud. When you aren't sure, ask.
