---
name: edit-strings-in-carton
description: "WHAT: changing what a CartON concept says, so that what it said before is not lost. WHEN: a description is wrong or out of date, or a write was refused because the concept already says something."
---

# Change what a concept says

A concept says one thing, so a second text for it is refused until you say what it is. Read it first with `get_concept`, then choose:

| what you have | do |
|---|---|
| what holds now, in place of what it says | `add_concept` with `desc_update_mode="replace"` and the whole new description. What stood there is kept as `<name>_V<number>` |
| a wrong word or sentence in it | where the CartON takes it, `desc_update_mode="edit"`: `old_str_for_edit_case` the words there now, `concept` the words to put there. A hosted CartON takes no `edit` from a connector and says so: send the whole description, corrected, with `replace` |
| a further thing | a concept of its own, `part_of` this one or related to it |
| the whole concept no longer holds | `mark_invalid`, with `why`, and `instead` the concept that holds now, written first |
| a better name | `rename_concept` |

`is_a`, `part_of`, `instantiates`, `produces`, `domain`, `subdomain` and `personal_domain` are asked for each time: give them as they hold now.
**Relationships are added, never replaced.** One the concept had before stays beside the new one: take it away with `remove_relationship` when it holds no more.

**An `edit`** needs words that stand in the description exactly once; take them from what you just read. The answer says that it is queued, never that it
was made: read the concept again. If it didn't change, its property `kv_edit_error` says why.

## Next

- a status or a date, which is no text → `set_properties` (`carton-write-channels`)
- the write was refused for another reason → `retry-a-failed-write`
