---
name: build-and-activate-a-bundle
description: "WHAT: putting CartON concepts about one subject into a collection, and taking that subject up again from it. WHEN: work on a subject ends, or begins again in a new conversation."
---

# A collection to take up again

A collection is a concept whose members come back together. Activated at the start of a conversation, it stands in for reading everything again.

**Make one:** `create_collection` with a name that says its subject (`Kitchen_Renovation_Collection`), a description of what it is for, and its members,
which must be there already. Concepts written a moment ago take about a second to land.

**Add to one:** `add_to_collection`. Read the answer: it names each concept it didn't find and so left out.

**Take it up:** `list_collections` if the name isn't known, then `activate_collection`. It gives each member with what it says; `depth` above 1 goes on into
their parts. What it stopped at stands first, with why: read that before you say something is missing. A member's status or date is read with `get_concept`.

A domain is a collection by itself: activate its name to see what was written under it.

## Keep it good

- Members that each say one thing. One that is itself a whole of many gets a collection of its own.
- Add a new concept the moment you write it, or the collection grows old.
- Tell the person the collection's name. One that nobody can name isn't found.

## Next

- the subject isn't there as concepts yet → `model-anything-in-carton`
